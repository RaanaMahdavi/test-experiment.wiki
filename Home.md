import os
import json
import time
import random
import httpx
import re
import unicodedata
from pathlib import Path
from decimal import Decimal
from typing import Dict, Optional, List
from concurrent.futures import ThreadPoolExecutor
from openai import AzureOpenAI
from openai import APIConnectionError, RateLimitError
from .pricing_engine import apply_indexation_to_services_table, recompute_total_fee_if_missing
from .fewshot_examples import default_fewshot
from .merge import merge_entities
from datetime import datetime, timedelta

from src.document_ai.contract_cache import get_or_build_contract_cache
from src.template_renderer import _build_wijzigingen_section_lines
from .entity_definitions import (
    ENTITY_KEYS_EN, ENTITY_KEYS_NL,
    CONTRACT_BASE_KEYS_EN, CONTRACT_BASE_KEYS_NL,
    EMAIL_CHANGE_KEYS_EN, EMAIL_CHANGE_KEYS_NL,
)
from .prompts import (
    build_contract_prompt,
    build_email_prompt,
    build_amendment_prompt,
)

def _load_storage_secrets() -> dict:
    raw = os.environ.get("STORAGE_SECRETS", "")
    if not raw:
        raise ValueError("STORAGE_SECRETS is not set")
    try:
        return json.loads(raw)
    except json.JSONDecodeError as e:
        raise ValueError(f"STORAGE_SECRETS is not valid JSON: {e}") from e
    
def _norm_key(s: str) -> str:
    s = (s or "").strip().lower()
    s = unicodedata.normalize("NFKD", s)
    s = "".join(ch for ch in s if not unicodedata.combining(ch))  # remove accents
    s = re.sub(r"[^\w\s-]", "", s)  # remove punctuation
    s = re.sub(r"[\s-]+", "_", s)   # spaces/dashes -> underscore
    return s.strip("_")


KNOWN_ENTITY_LOCATIONS = {
    "nn insurance eurasia n.v.": "Amsterdam, Netherlands",
    "nationale-nederlanden schadeverzekering maatschappij n.v.": "'s-Gravenhage, Netherlands",
    "nationale-nederlanden levensverzekering maatschappij n.v.": "Rotterdam, Netherlands",
    "nationale-nederlanden bank n.v.": "'s-Gravenhage, Netherlands",
}

CANONICAL_ANNEX_KEY = {
    # SaaS
    "saas": "saas",
    "software_as_a_service": "saas",
    "software_as_a_service_": "saas",
    "softwareasaservice": "saas",
    "software_service": "saas",

    # Implementatie
    "implementatie": "implementatiediensten",
    "implementatiediensten": "implementatiediensten",
    "implementation": "implementatiediensten",
    "implementation_services": "implementatiediensten",

    # Finance (collapse all finance subkeys to financieel)
    "financien": "financieel",
    "financien_": "financieel",
    "financien_pricing": "financieel",
    "financieel": "financieel",
    "financieel_pricing": "financieel",
    "financieel_facturering": "financieel",
    "financieel_indexatie": "financieel",
    "finance": "financieel",
    "financial": "financieel",
    "pricing": "financieel",
    "billing": "financieel",
    "facturering": "financieel",
    "indexatie": "financieel",

    # Governance
    "governance_communicatie": "governance_communicatie",
    "governance_communication": "governance_communicatie",
    "governance": "governance_communicatie",
    "communicatie": "governance_communicatie",

    # Services / Diensten
    "diensten": "diensten",
    "dienstverlening": "diensten",
    "services": "diensten",
}
# ANNEX UPDATE PROMPTS
ANNEX_UPDATE_PROMPT_NL = """
Je bent een zeer nauwkeurige juridisch schrijfassistent.

Je krijgt:
1) De ORIGINELE tekst van een contract-bijlage (zoals die nu in het contract staat).
2) De WIJZIGINGEN uit een e-mail (alleen de relevante passages voor deze bijlage).

Je taak:
- Schrijf de VOLLEDIG bijgewerkte bijlage-tekst in het Nederlands.
- Neem de structuur, nummering, kopjes en stijl van de originele bijlage over.
- Verwerk de wijzigingen uit de e-mail zodanig dat de nieuwe tekst de actuele afspraken weergeeft.
- Laat tekst die niet geraakt wordt door de wijziging zoveel mogelijk ongewijzigd.
- Vervang oude bedragen/voorwaarden door nieuwe waar de e-mail dat expliciet doet.
- Voeg geen extra voorwaarden toe die niet in contract of e-mail staan.
- Verwijder geen onderdelen tenzij dat duidelijk uit de e-mail blijkt.
- **Als de originele bijlage tabellen bevat, geef deze dan terug als Markdown-tabel
  (regels die beginnen en eindigen met `|`, met een header-rij en een scheidings-rij).**
- Behoud exact de bestaande nummering van artikelen en subartikelen (zoals 1., 1.1., 2., 2.1., enz.).
- Als de originele bijlage géén nummering heeft maar wél duidelijke sectiekoppen, voeg dan consistente nummering toe:
  hoofdniveau: 1., 2., 3. ...
  subniveau: 1.1., 1.2., 2.1. ...
- Gebruik nooit bulletpoints als vervanging van nummering.
- Laat kopjes niet “zweven”: elk kopje moet óf genummerd zijn óf onderdeel zijn van een genummerde sectie.
Output:
- Alleen de volledige bijgewerkte bijlage-tekst (plain text).
- Geen JSON, geen uitleg, geen extra commentaar.
"""
ANNEX_UPDATE_PROMPT_EN = """
You are a precise legal drafting assistant.
You receive:
1) The ORIGINAL text of a contract annex (as it currently appears in the contract).
2) The CHANGES from an email (only the relevant passages for this annex).

Your task:
- Produce the FULLY UPDATED annex text in the same language as the original.
- Preserve structure, numbering, headings, and style of the original annex.
- Apply the changes from the email so that the new text reflects the updated agreement.
- Keep parts that are not affected by the email unchanged.
- Replace old amounts/conditions by the new ones where the email clearly specifies a change.
- Do NOT invent new clauses that are not supported by the contract or email.
- Do NOT remove sections unless the email clearly states they should be removed.
- **If the original annex contains tables, reproduce them as Markdown tables
  (lines starting and ending with `|`, with a header row and a separator row).**
- Preserve existing section and subsection numbering exactly (e.g., 1., 1.1., 2., 2.1., etc.).
- If the original annex has no numbering but has clear section headings, add consistent numbering:
  top level: 1., 2., 3. ...
  sub level: 1.1., 1.2., 2.1. ...
- Never use bullets as a replacement for numbering.
- Do not leave headings unnumbered when they represent sections.
Output:
- Only the full updated annex text (plain text).
- No JSON, no explanation, no additional commentary.
"""
class LLMEntityExtractor:
    def __init__(self, language: Optional[str] = None, ca_cert_path: Optional[str] = None):
        self.language = language.lower() if language else None
        self.ca_cert_path = ca_cert_path

        secrets = _load_storage_secrets()

        azure_openai_key = secrets.get("KV_AZURE_OPENAI_KEY") or secrets.get("AZURE_OPENAI_KEY")
        azure_openai_endpoint = secrets.get("KV_AZURE_OPENAI_ENDPOINT") or secrets.get("AZURE_OPENAI_ENDPOINT")
        azure_openai_deployment = secrets.get("KV_AZURE_OPENAI_DEPLOYMENT") or secrets.get("AZURE_OPENAI_DEPLOYMENT") or "gpt-4o"

        if not azure_openai_key:
            raise ValueError("KV_AZURE_OPENAI_KEY missing in STORAGE_SECRETS")
        if not azure_openai_endpoint:
            raise ValueError("KV_AZURE_OPENAI_ENDPOINT missing in STORAGE_SECRETS")

        http_client = None
        if self.ca_cert_path:
            http_client = httpx.Client(verify=self.ca_cert_path, timeout=60.0)
            print(f" AzureOpenAI will use custom CA cert: {self.ca_cert_path}")

        self.client = AzureOpenAI(
            api_key=azure_openai_key,
            azure_endpoint=azure_openai_endpoint,
            api_version="2024-05-01-preview",
            http_client=http_client,
        )

        self.deployment_name = azure_openai_deployment

    @staticmethod
    def _split_contract_email(full_text: str):
        marker = "===== EMAIL / AMENDMENT COMMUNICATION ====="
        if marker in full_text:
            c, e = full_text.split(marker, 1)
            return c.strip(), e.strip()
        return full_text.strip(), ""

    @staticmethod
    def _split_amendment_contract_email(full_text: str):
        amend_marker = "===== PREVIOUS AMENDMENT DOCUMENT ====="
        contract_marker = "===== ORIGINAL CONTRACT DOCUMENTS ====="
        email_marker = "===== EMAIL / AMENDMENT COMMUNICATION ====="

        amendment_text = ""
        contract_text = ""
        email_text = ""

        # split off email
        if email_marker in full_text:
            before_email, email_text = full_text.split(email_marker, 1)
            email_text = email_text.strip()
        else:
            before_email = full_text

        # split amendment + contract
        if amend_marker in before_email and contract_marker in before_email:
            _, rest = before_email.split(amend_marker, 1)
            amendment_part, contract_part = rest.split(contract_marker, 1)
            amendment_text = amendment_part.strip()
            contract_text = contract_part.strip()
        elif contract_marker in before_email:
            _, contract_part = before_email.split(contract_marker, 1)
            contract_text = contract_part.strip()
        else:
            contract_text = before_email.strip()

        return amendment_text, contract_text, email_text
    

    @staticmethod
    def _normalize_entity_name(name: str) -> str:
        s = (name or "").strip().lower()
        s = unicodedata.normalize("NFKD", s)
        s = "".join(ch for ch in s if not unicodedata.combining(ch))
        s = re.sub(r"\s+", " ", s)
        return s
    
    def _derive_baseline_article_phrase(self, text: str, lang: str) -> str:
        head = (text or "")[:3000].lower()

        if lang == "en":
            if "sub framework agreement" in head:
                return "a sub framework agreement"
            if "work order" in head:
                return "a work order"
            return "an agreement"


        if "sub-raamovereenkomst" in head or "sub framework agreement" in head:
            return "een sub-raamovereenkomst"
        if "opdracht" in head or "work order" in head:
            return "een opdracht"
        return "een overeenkomst"
    def _apply_known_entity_locations(self, final_json: dict, output_lang: str) -> None:
        if output_lang == "en":
            nn_entity_key = "NN Entity"
            supplier_entity_key = "Supplier Entity"
            nn_place_key = "NN Location"
            supplier_place_key = "Supplier Location"
        else:
            nn_entity_key = "NN Entiteit"
            supplier_entity_key = "Leverancier Entiteit"
            nn_place_key = "NN Plaats"
            supplier_place_key = "Leverancier Plaats"

        nn_entity = self._normalize_entity_name(final_json.get(nn_entity_key, ""))
        supplier_entity = self._normalize_entity_name(final_json.get(supplier_entity_key, ""))

        known_nn_place = KNOWN_ENTITY_LOCATIONS.get(nn_entity)
        known_supplier_place = KNOWN_ENTITY_LOCATIONS.get(supplier_entity)

        if known_nn_place:
            final_json[nn_place_key] = known_nn_place

        if known_supplier_place:
            final_json[supplier_place_key] = known_supplier_place


    def _detect_language(self, text: str) -> str:
        head = text[:1800].lower()
        nl = ["overeenkomst", "bijlage", "leverancier", "ingangsdatum"]
        en = ["agreement", "annex", "schedule", "supplier"]
        return "nl" if sum(w in head for w in nl) >= sum(w in head for w in en) else "en"

    def _detect_baseline_mode(self, contract_text: str) -> str:
        head = contract_text[:1500].lower()
        if "contractwijziging" in head or "amendment" in head:
            return "amendment"
        return "contract"
    def _derive_baseline_doc_label(self, text: str, lang: str) -> str:
        head = (text or "")[:3000].lower()

        if lang == "en":
            if "sub framework agreement" in head:
                return "Sub Framework Agreement"
            if "work order" in head:
                return "Work Order"
            if "services agreement" in head:
                return "Services Agreement"
            if "saas agreement" in head or "software as a service" in head:
                return "SaaS Agreement"
            if "framework agreement" in head:
                return "Framework Agreement"
            return "Agreement"

        if "sub-raamovereenkomst" in head or "sub framework agreement" in head:
            return "SUB-RAAMOVEREENKOMST"
        if "raamovereenkomst" in head or "framework agreement" in head:
            return "RAAMOVEREENKOMST"
        if "opdracht" in head or "work order" in head:
            return "OPDRACHT"
        if "dienstenovereenkomst" in head:
            return "DIENSTENOVEREENKOMST"
        if "saas" in head or "software as a service" in head:
            return "SAAS-OVEREENKOMST"
        return "OVEREENKOMST"

    def _extract_framework_contract_number(self, text: str) -> str:
        t = text or ""

        patterns = [
            r'framework agreement with contract number\s+(C\d+)',
            r'raamovereenkomst.*?contractnummer\s+(C\d+)',
            r'contract number\s+(C\d+)\s*\(?[\"“]?FA[\"”]?\)?',
        ]

        for pat in patterns:
            m = re.search(pat, t, flags=re.IGNORECASE | re.DOTALL)
            if m:
                return m.group(1).strip()

        return ""
    def _derive_next_amendment_version(self, amendment_text: str, lang: str) -> str:
        text = amendment_text or ""
        if not text.strip():
            return ""

        patterns = [
            r"\bAMENDMENT\s*NR\.?\s*([0-9]+)\b",
            r"\bAMENDMENT\s*NO\.?\s*([0-9]+)\b",
            r"\bCONTRACTWIJZIGING\s*NR\.?\s*([0-9]+)\b",
        ]

        for pat in patterns:
            m = re.search(pat, text, flags=re.IGNORECASE)
            if m:
                return str(int(m.group(1)) + 1)

        return ""
    # -----------------------------------------------------
    # LLM helpers
    def _call_llm_json(
        self,
        system_prompt: str,
        user_text: str,
        lang: str,
        use_examples: bool,
        label: str,
    ) -> Dict:

        """
        For JSON-style extractions (contract + email passes).
        """

        if not user_text.strip():
            return {}

        messages = [{"role": "system", "content": system_prompt}]

        if use_examples:
            for ex in default_fewshot(lang):
                messages.append({"role": "user", "content": ex["text"]})
                messages.append({
                    "role": "assistant",
                    "content": json.dumps(ex["entities"], ensure_ascii=False),
                })

        messages.append({"role": "user", "content": user_text})

        retries = 5
        base_delay = 2.0

        for attempt in range(retries):
            try:
                response = self.client.chat.completions.create(
                    model=self.deployment_name,
                    messages=messages,
                    temperature=0.0,
                )

                raw = response.choices[0].message.content.strip()
                # print("\n" + "=" * 120)
                # print(f" RAW GPT OUTPUT [{label}]")
                # print(raw)
                # print("=" * 120 + "\n")

                try:
                    return json.loads(raw)
                except Exception:
                    # try to salvage JSON block
                    return json.loads(raw[raw.find("{"): raw.rfind("}") + 1])

            except (APIConnectionError, RateLimitError):
                if attempt == retries - 1:
                    raise
                sleep = base_delay * (2 ** attempt) + random.random()
                print(f"⚠️ OpenAI retry in {sleep:.1f}s")
                time.sleep(sleep)

    def _call_llm_text(
        self,
        system_prompt: str,
        user_text: str,
        label: str,
    ) -> str:
        """
        For free-form text outputs (Step 3: updated annex text).
        """

        if not user_text.strip():
            return ""

        messages = [
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": user_text},
        ]

        retries = 5
        base_delay = 2.0

        for attempt in range(retries):
            try:
                resp = self.client.chat.completions.create(
                    model=self.deployment_name,
                    messages=messages,
                    temperature=0.0,
                )
                raw = resp.choices[0].message.content.strip()

                # print("\n" + "=" * 120)
                # print(f" RAW GPT OUTPUT [{label}]")
                # print(raw)
                # print("=" * 120 + "\n")
                return raw
            except (APIConnectionError, RateLimitError):
                if attempt == retries - 1:
                    raise
                sleep = base_delay * (2 ** attempt) + random.random()
                # print(f" OpenAI retry in {sleep:.1f}s (text call)")
                time.sleep(sleep)
    # STEP 3: merge original annex + email delta
    @staticmethod
    def _stitch_lonely_numbers(text: str) -> str:
        if not text:
            return ""

        lines = text.splitlines()
        out = []
        i = 0
        num_re = re.compile(r'^\s*(\d+(?:\.\d+)*\.)\s*$')  # "1." or "1.1." alone

        while i < len(lines):
            cur = lines[i].rstrip()
            m = num_re.match(cur)
            if m and i + 1 < len(lines):
                nxt = (lines[i + 1] or "").strip()
                if nxt:
                    out.append(f"{m.group(1)} {nxt}")
                    i += 2
                    continue

            out.append(cur)
            i += 1

        return "\n".join(out).strip()
    
    def _update_annex_with_email(
        self,
        lang: str,
        original_annex: str,
        email_delta: str,
        label: str,
    ) -> str:
        """
        Returns the FULL updated annex text:
            updated = original_annex ⊕ email_delta
        """

        original = (original_annex or "").strip()
        delta = (email_delta or "").strip()

        if not original and not delta:
            return ""
        if original and not delta:
            # No changes: return original text.
            return original
        if delta and not original:
            # No original section found
            return delta

        system_prompt = ANNEX_UPDATE_PROMPT_NL if lang == "nl" else ANNEX_UPDATE_PROMPT_EN

        user_text = (
            "===== ORIGINELE BIJLAGE / ORIGINAL ANNEX =====\n"
            f"{original}\n\n"
            "===== WIJZIGINGEN UIT E-MAIL / CHANGES FROM EMAIL =====\n"
            f"{delta}\n\n"
            "Schrijf nu de VOLLEDIG bijgewerkte bijlage-tekst / Now write the FULL updated annex text.\n"
            "Als de originele bijlage tabellen bevat, behoud dan exact dezelfde tabelstructuur (zelfde rijen en kolommen) "
            "en geef deze tabellen weer als markdown-tabel met |kolom1|kolom2|...|.\n"
            "If the original annex contains tables, keep exactly the same table structure (same rows and columns) and "
            "output those tables as markdown with pipe-separated rows like |col1|col2|...|."
        )

        updated = self._call_llm_text(system_prompt, user_text, label=label)
        return updated.strip()
    
    def _build_inline_finance_table_from_email(self, email_text: str, contract_number: str, lang: str) -> str:
        if not email_text or not contract_number:
            return ""

        # find the structured procurement block that contains this contract number
        block_match = re.search(
            rf"--- BLOCK \d+ START ---\s*(.*?\b{re.escape(contract_number)}\b.*?)(?=--- BLOCK \d+ END ---)",
            email_text,
            flags=re.IGNORECASE | re.DOTALL,
        )
        if not block_match:
            return ""

        block = block_match.group(1)
        lines = [ln.strip() for ln in block.splitlines() if ln.strip()]
        if not lines:
            return ""

        header_idx = None
        for i, line in enumerate(lines):
            if line.lower() == "resource":
                header_idx = i
                break

        if header_idx is None:
            return ""

        tail = []
        for line in lines[header_idx:]:
            low = line.lower()
            if low.startswith("naam en e-mailadres contactpersoon leverancier"):
                break
            if low.startswith("dienen voor de verlenging"):
                break
            if low.startswith("reden verlenging"):
                break
            if low.startswith("akkoord business owner"):
                break
            tail.append(line)

        header_labels = {
            "resource",
            "rol",
            "role",
            "maximum # dagen indien t&m",
            "maximum # days indien t&m",
            "maximum # days if t&m",
            "dagelijks tarief in eur indien t&m",
            "daily rate in eur if t&m",
            "totale vergoeding in eur indien t&m",
            "total compensation in eur if t&m",
            "totaal",
            "total",
        }

        values = [line for line in tail if line.lower() not in header_labels]

        if len(values) < 5:
            return ""

        resource = values[0]
        role = values[1]
        days = values[2]
        rate = values[3]
        row_total = values[4]
        grand_total = values[5] if len(values) > 5 else row_total

        if lang == "en":
            headers = [
                "Resource",
                "Role",
                "Maximum # Days if T&M",
                "Daily rate in EUR if T&M",
                "Total compensation in EUR if T&M",
            ]
            total_label = "Total"
        else:
            headers = [
                "Resource",
                "Rol",
                "Maximum # dagen indien T&M",
                "Dagelijks tarief in EUR indien T&M",
                "Totale vergoeding in EUR indien T&M",
            ]
            total_label = "Totaal"

        def row(vals: list[str]) -> str:
            return "| " + " | ".join(vals) + " |"

        return "\n".join([
            row(headers),
            row(["---"] * len(headers)),
            row([resource, role, days, rate, row_total]),
            row([total_label, "", "", "", grand_total]),
        ])
    

    def extract_entities(
        self,
        full_text: str,
        pdf_path: Optional[str] = None,
    ) -> Dict[str, dict]:

        amendment_text, contract_text, email_text = self._split_amendment_contract_email(full_text)


        output_lang = self._detect_language(contract_text)  # schema/output language locked to contract/template
        email_lang = self._detect_language(email_text) if email_text.strip() else output_lang
        baseline_mode = "amendment" if amendment_text.strip() else self._detect_baseline_mode(contract_text)
        
        # contract_prompt = (
        #     build_amendment_prompt(output_lang)
        #     if baseline_mode == "amendment"
        #     else build_contract_prompt(output_lang)
        # )

        # email_prompt = build_email_prompt(output_lang, email_lang)

        def _extract_clause_ref(text: str, heading_words: list[str]) -> str:
            for line in (text or "").splitlines():
                s = line.strip()
                if not s:
                    continue

                m = re.match(r"^(\d+)\.\s+(.+)$", s)
                if not m:
                    continue

                title = m.group(2).strip().lower()
                if any(w.lower() in title for w in heading_words):
                    return m.group(1)

            return ""

        

        # prompts
        amend_prompt = build_amendment_prompt(output_lang)   # baseline from latest amendment
        contract_prompt = build_contract_prompt(output_lang) # fallback baseline from original contract
        email_prompt = build_email_prompt(output_lang, email_lang)
        contract_number_for_email = (
            re.search(r"\bC\d{8,}\b", contract_text or "") or
            re.search(r"\bC\d{8,}\b", email_text or "")
        )
        contract_number_for_email = contract_number_for_email.group(0) if contract_number_for_email else ""

        def _overlay_nonempty(base: dict, overlay: dict) -> dict:
            out = dict(base or {})
            for k, v in (overlay or {}).items():
                if isinstance(v, str) and v.strip():
                    out[k] = v
                elif isinstance(v, list) and v:
                    out[k] = v
                elif isinstance(v, dict) and v:
                    out[k] = v
            return out

        def _compact_email_for_llm(email_text: str, contract_number: str = "") -> str:
            text = email_text or ""
            if len(text) <= 30000:
                return text

            keywords = [
            contract_number,
            "contract number",
            "contractnummer",
            "agreement",
            "overeenkomst",
            "work order",
            "opdracht",
            "amendment",
            "contractwijziging",
            "extend",
            "extension",
            "verlengen",
            "verlenging",
            "term",
            "looptijd",
            "effective date",
            "ingangsdatum",
            "end date",
            "einddatum",
            "budget",
            "cap",
            "capped",
            "maximum",
            "maximaal",
            "fee",
            "fees",
            "price",
            "pricing",
            "rate",
            "rates",
            "tarief",
            "tarieven",
            "vergoeding",
            "fixed",
            "vast",
            "monthly",
            "maandelijks",
            "invoice",
            "invoicing",
            "factuur",
            "facturering",
            "approval",
            "goedkeuring",
            "table",
            "tabel",
            "clause",
            "artikel",
            "annex",
            "schedule",
            "bijlage",
        ]

            chunks = []
            lower = text.lower()

            for kw in keywords:
                if not kw:
                    continue
                pos = lower.find(str(kw).lower())
                if pos == -1:
                    continue
                start = max(0, pos - 3500)
                end = min(len(text), pos + 6000)
                chunk = text[start:end].strip()
                if chunk and chunk not in chunks:
                    chunks.append(chunk)

            head = text[:8000].strip()
            tail = text[-8000:].strip()

            out = [
                "===== EMAIL HEAD =====",
                head,
                "===== RELEVANT EMAIL CHUNKS =====",
                "\n\n--- CHUNK ---\n\n".join(chunks),
                "===== EMAIL TAIL =====",
                tail,
            ]

            return "\n\n".join(p for p in out if p).strip()

        # prompts
        amend_prompt = build_amendment_prompt(output_lang)
        contract_prompt = build_contract_prompt(output_lang)
        email_prompt = build_email_prompt(output_lang, email_lang)

        def _extract_original_table_context(contract_text: str) -> str:
            tables = []
            lines = (contract_text or "").splitlines()

            for i, line in enumerate(lines):
                if "===== ORIGINAL PDF TABLE" not in line:
                    continue

                context_start = max(0, i - 5)
                block = lines[context_start:i] + [line]

                j = i + 1
                while j < len(lines):
                    if lines[j].startswith("===== ORIGINAL PDF TABLE"):
                        break
                    if lines[j].startswith("===== EMAIL"):
                        break
                    block.append(lines[j])
                    j += 1

                text_block = "\n".join(block).strip()
                low = text_block.lower()

                if any(k in low for k in [
                    "service",
                    "services",
                    "budget",
                    "fee",
                    "fees",
                    "tarief",
                    "vergoeding",
                    "description",
                    "omschrijving",
                    "finances",
                    "finance",
                    "financi",
                ]):
                    tables.append(text_block)

            return "\n\n".join(tables[:3]).strip()[:12000]
        def _extract_original_table_hint(original_table_context: str) -> dict:
            ctx = original_table_context or ""
            if not ctx.strip():
                return {}

            headers = []
            for line in ctx.splitlines():
                s = line.strip()
                if s.startswith("|") and s.endswith("|"):
                    headers = [c.strip() for c in s.strip("|").split("|")]
                    break

            low = ctx.lower()

            clause = ""
            section = ""

            clause_patterns = [
                r"(?im)^\s*(\d+(?:\.\d+)*)\.?\s+(description|omschrijving)\b",
                r"(?im)^\s*(\d+(?:\.\d+)*)\.?\s+(finances|finance|fees|budget|financi[eë]n|tarieven|vergoeding)\b",
                r"(?im)^\s*(\d+(?:\.\d+)*)\.?\s+([A-Z][A-Za-z &/.-]{2,})\b",
            ]

            for pat in clause_patterns:
                matches = list(re.finditer(pat, ctx))
                if matches:
                    m = matches[-1]
                    clause = m.group(1)
                    title = m.group(2).lower()
                    if title in {"description", "omschrijving"}:
                        section = "DESCRIPTION"
                    elif any(w in title for w in ["finance", "finances", "fees", "budget", "financi", "tarieven", "vergoeding"]):
                        section = "FINANCES"
                    break

            if not section:
                if "supplier shall provide the following services" in low or headers == ["Service", "Budget"]:
                    section = "DESCRIPTION"
                elif any(w in low for w in ["finance", "finances", "fees", "budget"]):
                    section = "FINANCES"

            if not clause and section == "DESCRIPTION":
                clause = "2"

            if not clause:
                return {}

            return {
                "target_clause": f"Clause {clause}",
                "target_section": section,
                "headers": headers,
            }


        def _force_table_patch_to_original_location(table_plan: dict, original_hint: dict, lang: str) -> dict:
            if not isinstance(table_plan, dict) or not table_plan:
                return table_plan
            if not isinstance(original_hint, dict) or not original_hint.get("headers"):
                return table_plan

            forced = dict(table_plan)
            original_headers = original_hint.get("headers") or []

            if lang == "en":
                forced["target_clause"] = forced.get("target_clause") or original_hint.get("target_clause") or ""
                forced["target_section"] = forced.get("target_section") or original_hint.get("target_section") or ""
                forced["table_type"] = "original_shape"
            else:
                forced["doel_artikel"] = forced.get("doel_artikel") or original_hint.get("target_clause") or ""
                forced["doel_sectie"] = forced.get("doel_sectie") or original_hint.get("target_section") or ""
                forced["tabel_type"] = "originele_vorm"

            forced["headers"] = original_headers
            return forced

        def _clean_additional_table_plans(raw, lang: str) -> list[dict]:
            if isinstance(raw, str) and raw.strip().startswith("["):
                try:
                    raw = json.loads(raw)
                except Exception:
                    raw = []

            if not isinstance(raw, list):
                return []

            cleaned = []
            seen = set()

            for plan in raw:
                if not isinstance(plan, dict):
                    continue

                flag = plan.get("has_table_change") if lang == "en" else plan.get("heeft_tabelwijziging")
                table_type = str(plan.get("table_type") or plan.get("tabel_type") or "").lower()
                headers = plan.get("headers") or []
                rows = plan.get("rows") or []
                intro = plan.get("intro_clause") or ""

                if str(flag).lower() not in {"yes", "ja"}:
                    continue
                if table_type in {"reference_only", "referentie", "reference"}:
                    continue
                if not headers or not rows:
                    continue

                sig = (
                    re.sub(r"\s+", " ", intro.strip().lower()),
                    tuple(str(h).strip().lower() for h in headers),
                )
                if sig in seen:
                    continue

                seen.add(sig)
                cleaned.append(plan)

            return cleaned

        original_table_context = _extract_original_table_context(contract_text)
        original_table_hint = _extract_original_table_hint(original_table_context)
        email_text_for_llm = _compact_email_for_llm(email_text, contract_number_for_email)

        def _debug_snippet(label: str, text: str, needle: str) -> None:
            low = (text or "").lower()
            pos = low.find(needle.lower())
            print(f"[DEBUG {label} pos {needle}]", pos)
            if pos >= 0:
                start = max(0, pos - 1200)
                end = min(len(text), pos + 2500)
                print(f"[DEBUG {label} snippet {needle}]")
                print(text[start:end])

        _debug_snippet("email", email_text, "Frank!Development")
        _debug_snippet("email", email_text, "Investering")
        _debug_snippet("email", email_text, "budget")
        _debug_snippet("email", email_text, "Looptijd")
        _debug_snippet("email", email_text, "815")
        _debug_snippet("email", email_text, "15")
                
        with ThreadPoolExecutor(max_workers=1) as ex:
            fut_amend = ex.submit(
                self._call_llm_json,
                amend_prompt,
                amendment_text,
                output_lang,
                True,
                "AMENDMENT BASELINE PASS",
            )
            fut_contract = ex.submit(
                self._call_llm_json,
                contract_prompt,
                contract_text,
                output_lang,
                True,
                "CONTRACT FALLBACK PASS",
            )
            fut_email = ex.submit(
                self._call_llm_json,
                email_prompt,
                email_text_for_llm,
                output_lang,
                False,
                "EMAIL PASS",
            )

            amend_data = fut_amend.result() if amendment_text.strip() else {}
            contract_data = fut_contract.result()
            email_data = fut_email.result()
            amend_data = amend_data or {}
            contract_data = contract_data or {}
            email_data = email_data or {}

            if output_lang == "en" and isinstance(email_data.get("Table Patch Plan"), dict):
                original_model_plan = dict(email_data["Table Patch Plan"])

                forced_plan = _force_table_patch_to_original_location(
                    email_data["Table Patch Plan"],
                    original_table_hint,
                    output_lang,
                )

                email_data["Table Patch Plan"] = forced_plan

               
                email_data["Additional Table Patch Plans"] = _clean_additional_table_plans(
                    email_data.get("Additional Table Patch Plans"),
                    "en",
                )

            if output_lang == "nl" and isinstance(email_data.get("Tabel Wijzigingsplan"), dict):
                original_model_plan = dict(email_data["Tabel Wijzigingsplan"])

                forced_plan = _force_table_patch_to_original_location(
                    email_data["Tabel Wijzigingsplan"],
                    original_table_hint,
                    output_lang,
                )

                email_data["Tabel Wijzigingsplan"] = forced_plan

                email_data["Aanvullende Tabel Wijzigingsplannen"] = _clean_additional_table_plans(
                    email_data.get("Aanvullende Tabel Wijzigingsplannen"),
                    "nl",
                )

            print("[DEBUG email Change Plan]", email_data.get("Change Plan"))
            print("[DEBUG email contains Frank]", "Frank!Development" in email_text)
            print("[DEBUG email contains 15000]", "15.000" in email_text or "15000" in email_text)
            print("[DEBUG email contains 815]", "815,50" in email_text or "815.50" in email_text)
            print("[DEBUG email Table Patch Plan]", email_data.get("Table Patch Plan"))
            print("[DEBUG email Tabel Wijzigingsplan]", email_data.get("Tabel Wijzigingsplan"))
            print("[DEBUG email Budget Increase Amount]", email_data.get("Budget Increase Amount"))
            print("[DEBUG email Budgetverhoging Bedrag]", email_data.get("Budgetverhoging Bedrag"))
            print("[DEBUG email Schedule Finance Changed]", email_data.get("Schedule Finance Changed"))
            print("[DEBUG email Schedule Services Changed]", email_data.get("Schedule Services Changed"))
            print("[DEBUG email Bijlage Financieel Gewijzigd]", email_data.get("Bijlage Financieel Gewijzigd"))
            print("[DEBUG email Bijlage Diensten Gewijzigd]", email_data.get("Bijlage Diensten Gewijzigd"))
                    
        baseline = _overlay_nonempty(contract_data, amend_data)
        final_json = merge_entities(baseline, email_data, output_lang)
        finance_ref = _extract_clause_ref(
            contract_text,
            ["finances", "finance", "fees", "budget", "pricing", "financiën", "tarieven", "vergoeding"]
        )

        desc_ref = _extract_clause_ref(
            contract_text,
            ["description", "omschrijving"]
        )

        if output_lang == "en":
            final_json["Finance Clause Reference"] = (
                final_json.get("Finance Clause Reference")
                or email_data.get("Finance Clause Reference")
                or finance_ref
            )
            final_json["Description Clause Reference"] = (
                final_json.get("Description Clause Reference")
                or email_data.get("Description Clause Reference")
                or desc_ref
            )
            final_json["Table Patch Plan"] = (
                final_json.get("Table Patch Plan")
                or email_data.get("Table Patch Plan")
                or {}
            )
            final_json["Additional Table Patch Plans"] = (
                final_json.get("Additional Table Patch Plans")
                or email_data.get("Additional Table Patch Plans")
                or []
            )
            final_json["Clause Patch Plans"] = (
                final_json.get("Clause Patch Plans")
                or email_data.get("Clause Patch Plans")
                or []
            )
        else:
            final_json["Financieel Artikelnummer"] = (
                final_json.get("Financieel Artikelnummer")
                or email_data.get("Financieel Artikelnummer")
                or finance_ref
            )
            final_json["Omschrijving Artikelnummer"] = (
                final_json.get("Omschrijving Artikelnummer")
                or email_data.get("Omschrijving Artikelnummer")
                or desc_ref
            )
            final_json["Tabel Wijzigingsplan"] = (
                final_json.get("Tabel Wijzigingsplan")
                or email_data.get("Tabel Wijzigingsplan")
                or {}
            )

            final_json["Aanvullende Tabel Wijzigingsplannen"] = (
                final_json.get("Aanvullende Tabel Wijzigingsplannen")
                or email_data.get("Aanvullende Tabel Wijzigingsplannen")
                or []
            )
            final_json["Clausule Wijzigingsplannen"] = (
                final_json.get("Clausule Wijzigingsplannen")
                or email_data.get("Clausule Wijzigingsplannen")
                or []
            )
        # Determine document type from the ORIGINAL contract first, not from the amendment recital text.
        source_for_doc_type = contract_text or amendment_text

        if output_lang == "en":
            final_json["Baseline Article Phrase EN"] = self._derive_baseline_article_phrase(source_for_doc_type, "en")
            final_json["Baseline Doc Label"] = self._derive_baseline_doc_label(source_for_doc_type, "en")
        else:
            final_json["Baseline Article Phrase NL"] = self._derive_baseline_article_phrase(source_for_doc_type, "nl")
            final_json["Baseline Doc Label NL"] = self._derive_baseline_doc_label(source_for_doc_type, "nl")

        self._apply_known_entity_locations(final_json, output_lang)
        framework_contract_number = (
            self._extract_framework_contract_number(amendment_text)
            or self._extract_framework_contract_number(contract_text)
        )
        if framework_contract_number:
            final_json["Framework Contract Number"] = framework_contract_number
        next_version = self._derive_next_amendment_version(amendment_text, output_lang)
        if next_version:
            if output_lang == "en":
                final_json["Amendment Version"] = next_version
            else:
                final_json["Versie Wijziging"] = next_version
        def _is_blank(v):
            return not isinstance(v, str) or not v.strip()

        def _add_term(date_str: str, years: str = "", months: str = "") -> str:
            if not date_str:
                return ""

            base = None
            used_fmt = None
            for fmt in ("%d-%m-%Y", "%d-%m-%y", "%Y-%m-%d"):
                try:
                    base = datetime.strptime(date_str.strip(), fmt)
                    used_fmt = fmt
                    break
                except ValueError:
                    pass

            if base is None:
                return ""

            y = 0
            m = 0
            try:
                y = int(str(years).strip()) if str(years).strip() else 0
            except Exception:
                y = 0
            try:
                m = int(str(months).strip()) if str(months).strip() else 0
            except Exception:
                m = 0

            month = base.month - 1 + m
            year = base.year + y + month // 12
            month = month % 12 + 1

            # keep last valid day of target month
            import calendar
            day = min(base.day, calendar.monthrange(year, month)[1])

            result = base.replace(year=year, month=month, day=day)
            return result.strftime("%d-%m-%Y")
        def _next_day(date_str: str) -> str:
            if not date_str:
                return ""
            for fmt in ("%d-%m-%Y", "%d-%m-%y", "%Y-%m-%d"):
                try:
                    return (datetime.strptime(date_str.strip(), fmt) + timedelta(days=1)).strftime("%d-%m-%Y")
                except ValueError:
                    pass
            return ""
        def _parse_date(date_str: str):
            if not date_str:
                return None
            for fmt in ("%d-%m-%Y", "%d-%m-%y", "%Y-%m-%d"):
                try:
                    return datetime.strptime(date_str.strip(), fmt)
                except ValueError:
                    pass
            return None

        def _pick_latest_date(*values: str) -> str:
            dated = []
            for v in values:
                dt = _parse_date(v)
                if dt:
                    dated.append((dt, v.strip()))
            if not dated:
                return ""
            dated.sort(key=lambda x: x[0])
            return dated[-1][1]
        
        current_end = ""
        ext_months = ""
        email_new_end = ""
        computed_new_end = ""

        if output_lang == "en":
            baseline_current_end = (
                (baseline.get("Current End Date") or "").strip()
                or (baseline.get("End Date") or "").strip()
            )
            merged_current_end = (final_json.get("Current End Date") or "").strip()
            email_current_end = (email_data.get("Current End Date") or "").strip()

            current_end = _pick_latest_date(
                baseline_current_end,
                merged_current_end,
                email_current_end,
            )

            ext_years = (
                (email_data.get("Extension Years") or "").strip()
                or (final_json.get("Extension Years") or "").strip()
            )
            ext_months = (
                (email_data.get("Extension Months") or "").strip()
                or (final_json.get("Extension Months") or "").strip()
            )

            computed_new_end = _add_term(current_end, years=ext_years, months=ext_months)
            email_new_end = (email_data.get("New End Date") or "").strip()

            if _is_blank(final_json.get("Effective Date")):
                final_json["Effective Date"] = _next_day(current_end)

            email_new_end_dt = _parse_date(email_new_end)
            current_end_dt = _parse_date(current_end)

            if email_new_end_dt and current_end_dt and email_new_end_dt > current_end_dt:
                final_json["New End Date"] = email_new_end
            elif computed_new_end:
                final_json["New End Date"] = computed_new_end

            if current_end:
                final_json["Current End Date"] = current_end

            if (final_json.get("New End Date") or "").strip():
                final_json["End Date"] = final_json["New End Date"]



        if output_lang == "nl":
            baseline_current_end = (
                (baseline.get("Huidige Einddatum") or "").strip()
                or (baseline.get("Einddatum") or "").strip()
            )
            merged_current_end = (final_json.get("Huidige Einddatum") or "").strip()
            email_current_end = (email_data.get("Huidige Einddatum") or "").strip()

            current_end = _pick_latest_date(
                baseline_current_end,
                merged_current_end,
                email_current_end,
            )

            ext_years = (
                (email_data.get("Verlengingsjaren") or "").strip()
                or (final_json.get("Verlengingsjaren") or "").strip()
            )
            ext_months = (
                (email_data.get("Verlengingsmaanden") or "").strip()
                or (final_json.get("Verlengingsmaanden") or "").strip()
            )

            computed_new_end = _add_term(current_end, years=ext_years, months=ext_months)
            email_new_end = (email_data.get("Nieuwe Einddatum") or "").strip()

            if _is_blank(final_json.get("Ingangsdatum Wijziging")):
                final_json["Ingangsdatum Wijziging"] = _next_day(current_end)

            email_new_end_dt = _parse_date(email_new_end)
            current_end_dt = _parse_date(current_end)

            if email_new_end_dt and current_end_dt and email_new_end_dt > current_end_dt:
                final_json["Nieuwe Einddatum"] = email_new_end
            elif computed_new_end:
                final_json["Nieuwe Einddatum"] = computed_new_end

            if current_end:
                final_json["Huidige Einddatum"] = current_end

            if (final_json.get("Nieuwe Einddatum") or "").strip():
                final_json["Einddatum"] = final_json["Nieuwe Einddatum"]



        target_contract_number = (
            (final_json.get("Contract Number") or "").strip()
            if output_lang == "en"
            else (final_json.get("Contractnummer") or "").strip()
        )




        # print("[DATE DEBUG] baseline_mode:", baseline_mode)
        # print("[DATE DEBUG] current_end:", current_end)
        # print("[DATE DEBUG] ext_months:", ext_months)
        # print("[DATE DEBUG] email_new_end:", email_new_end)
        # print("[DATE DEBUG] computed_new_end:", computed_new_end)
        # print("[DEBUG] target_contract_number:", target_contract_number)
        # print("[DEBUG] inline_finance_md:", inline_finance_md)
        # print("[DEBUG] output_lang:", output_lang)
        # print("[DEBUG] baseline Effective Date:", baseline.get("Effective Date"))
        # print("[DEBUG] email Effective Date:", email_data.get("Effective Date"))
        # print("[DEBUG] final Effective Date:", final_json.get("Effective Date"))
        # print("[DEBUG] baseline Ingangsdatum Wijziging:", baseline.get("Ingangsdatum Wijziging"))
        # print("[DEBUG] email Ingangsdatum Wijziging:", email_data.get("Ingangsdatum Wijziging"))
        # print("[DEBUG] final Ingangsdatum Wijziging:", final_json.get("Ingangsdatum Wijziging"))
        # ALWAYS compute impacted_keys first
        if output_lang == "nl":
            impacted = final_json.get("Gewijzigde Bijlagen", []) or []
            impacted_keys_raw = [i.get("key") for i in impacted if isinstance(i, dict) and i.get("key")]
        else:
            impacted = final_json.get("Impacted Schedules", []) or []
            impacted_keys_raw = [i.get("key") for i in impacted if isinstance(i, dict) and i.get("key")]

        # normalize impacted keys -> canonical
        impacted_keys = []
        for k in impacted_keys_raw:
            nk = _norm_key(k)
            ck = CANONICAL_ANNEX_KEY.get(nk, nk)
            impacted_keys.append(ck)

        seen = set()
        impacted_keys = [k for k in impacted_keys if not (k in seen or seen.add(k))]

        # set meta
        final_json["_lang"] = output_lang
        final_json["_mode"] = baseline_mode

        print("[DEBUG final Table Patch Plan]", final_json.get("Table Patch Plan"))
        print("[DEBUG final Tabel Wijzigingsplan]", final_json.get("Tabel Wijzigingsplan"))
        print("[DEBUG final Description Clause Reference]", final_json.get("Description Clause Reference"))
        print("[DEBUG final Finance Clause Reference]", final_json.get("Finance Clause Reference"))
        print("[DEBUG final Omschrijving Artikelnummer]", final_json.get("Omschrijving Artikelnummer"))
        print("[DEBUG final Financieel Artikelnummer]", final_json.get("Financieel Artikelnummer"))
        print("[DEBUG final Budget Increase Amount]", final_json.get("Budget Increase Amount"))
        print("[DEBUG final Budgetverhoging Bedrag]", final_json.get("Budgetverhoging Bedrag"))
        print("[DEBUG final Extension Years]", final_json.get("Extension Years"))
        print("[DEBUG final Verlengingsjaren]", final_json.get("Verlengingsjaren"))
        print("[DEBUG final New End Date]", final_json.get("New End Date"))
        print("[DEBUG final Nieuwe Einddatum]", final_json.get("Nieuwe Einddatum"))
        lines = _build_wijzigingen_section_lines(final_json)
        if lines:
            if output_lang == "nl":
                final_json["Wijzigingen"] = "\n\n".join(lines)
            else:
                final_json["Changes Summary"] = "\n\n".join(lines)

        # EARLY RETURN if no annex updates needed
        if not impacted_keys:
            return {
                "contract_pass": contract_data,
                "email_pass": email_data,
                "final": final_json,
                "_lang": output_lang,
                "_mode": baseline_mode,
            }
        
        original_annex_by_key: Dict[str, str] = {}

        if impacted_keys and pdf_path:
            try:
                cache = get_or_build_contract_cache(Path(pdf_path), lang=output_lang)
                annex_index = cache["annex_index"]  # Dict[str, AnnexSlice]
                # show what annex_index contains
                print("[ANNEX DEBUG] keys in annex_index:", list(annex_index.keys()))
                for k, sl in annex_index.items():
                    print(
                        f"[ANNEX DEBUG] {k}: pages {sl.page_start+1}-{sl.page_end+1}, "
                        f"tables={len(sl.tables)}, text_len={len(sl.text)}"
                    )
                # existing logic
                def _annex_lookup_key(k: str) -> str:
                    # finance already canonicalized to "financieel"
                    return k
                
                for k in impacted_keys:
                    lk = _annex_lookup_key(k)
                    if lk in annex_index:
                        sl = annex_index[lk]
                        # using the method that includes tables if available
                        if hasattr(sl, "text_with_tables_markdown"):
                            original_annex_by_key[k] = sl.text_with_tables_markdown().strip()
                        else:
                            original_annex_by_key[k] = sl.text.strip()
                    else:
                        print(f"[ANNEX DEBUG] impacted key '{k}' mapped to '{lk}' not found in annex_index")

            except Exception as e:
                print(f" Annex index build failed: {e}")

        if output_lang == "en":
            final_json["Has Schedule Services"] = "yes" if original_annex_by_key.get("diensten") else ""
            final_json["Has Schedule Finance"] = "yes" if (
                original_annex_by_key.get("financieel")
                or original_annex_by_key.get("financieel_pricing")
                or original_annex_by_key.get("financieel_facturering")
                or original_annex_by_key.get("financieel_indexatie")
            ) else ""
            final_json["Has Schedule Governance & Communication"] = "yes" if original_annex_by_key.get("governance_communicatie") else ""
            final_json["Has Schedule SaaS"] = "yes" if original_annex_by_key.get("saas") else ""
            final_json["Has Schedule Implementation Services"] = "yes" if original_annex_by_key.get("implementatiediensten") else ""
        else:
            final_json["Heeft Bijlage Diensten"] = "ja" if original_annex_by_key.get("diensten") else ""
            final_json["Heeft Bijlage Financieel"] = "ja" if (
                original_annex_by_key.get("financieel")
                or original_annex_by_key.get("financieel_pricing")
                or original_annex_by_key.get("financieel_facturering")
                or original_annex_by_key.get("financieel_indexatie")
            ) else ""
            final_json["Heeft Bijlage Governance & Communicatie"] = "ja" if original_annex_by_key.get("governance_communicatie") else ""
            final_json["Heeft Bijlage Software as a Service"] = "ja" if original_annex_by_key.get("saas") else ""
            final_json["Heeft Bijlage Implementatiediensten"] = "ja" if original_annex_by_key.get("implementatiediensten") else ""


        # STEP 3: build FULL UPDATED annex text using LLM
        if impacted_keys:
            if output_lang == "nl":
                key_to_email_field = {
                    "governance_communicatie": "Bijlage Governance & Communicatie Gewijzigd",
                    "diensten": "Bijlage Diensten Gewijzigd",
                    "saas": "Bijlage Software as a Service Gewijzigd",
                    "implementatiediensten": "Bijlage Implementatiediensten Gewijzigd",
                }

            else:
                key_to_email_field = {
                    "governance_communicatie": "Schedule Governance & Communication Changed",
                    "diensten": "Schedule Services Changed",
                    "saas": "Schedule Software as a Service Changed",
                    "implementatiediensten": "Schedule Implementation Services Changed",
                }

            def _get_delta(field: str) -> str:
                val = email_data.get(field) or final_json.get(field) or ""
                if isinstance(val, str) and val.strip():
                    return val.strip()

                return ""

            def _annex_title_patterns_for_key(key: str, lang: str) -> list[str]:
                if lang == "nl":
                    if key in ("financieel_pricing", "financieel_facturering", "financieel_indexatie"):
                        return [
                            r'^\s*ANNEX\s*\d+\s*$',
                            r'^\s*BIJLAGE\b.*FINANCI[ËE]N.*$',
                            r'^\s*BIJLAGE\s*["“].*FINANCI[ËE]N.*["”]\s*$',
                        ]
                    if key == "governance_communicatie":
                        return [
                            r'^\s*ANNEX\s*\d+\s*$',
                            r'^\s*BIJLAGE\b.*GOVERNANCE.*$',
                            r'^\s*BIJLAGE\b.*COMMUNICATIE.*$',
                            r'^\s*BIJLAGE\b.*COMMUNICATION.*$',
                        ]
                else:
                    if key in ("financieel_pricing", "financieel_facturering", "financieel_indexatie"):
                        return [r'^\s*ANNEX\s*\d+\s*$', r'^\s*SCHEDULE\b.*FINANCE.*$']
                    if key == "governance_communicatie":
                        return [r'^\s*SCHEDULE\b.*GOVERNANCE.*$', r'^\s*ANNEX\s*\d+\s*$']
                    if key == "saas":
                        return [
                            r'^\s*(SCHEDULE|ANNEX)\b.*(SAAS|SOFTWARE\s+AS\s+A\s+SERVICE).*$', 
                            r'^\s*ANNEX\s*\d+\s*$'
                        ]
                    if key == "implementatiediensten":
                        return [
                            r'^\s*(SCHEDULE|ANNEX)\b.*(IMPLEMENTATION).*$', 
                            r'^\s*ANNEX\s*\d+\s*$'
                        ]

                return [r'^\s*ANNEX\s*\d+\s*$']
            
            def _stitch_lonely_numbers_local(text: str) -> str:
                if not text:
                    return ""
                lines = text.splitlines()
                out = []
                i = 0
                num_re = re.compile(r'^\s*(\d+(?:\.\d+)*\.)\s*$')
                while i < len(lines):
                    cur = lines[i].rstrip()
                    m = num_re.match(cur)
                    if m and i + 1 < len(lines):
                        nxt = (lines[i + 1] or "").strip()
                        if nxt:
                            out.append(f"{m.group(1)} {nxt}")
                            i += 2
                            continue
                    out.append(cur)
                    i += 1
                return "\n".join(out).strip()

            def _fix_word_number_lines(text: str) -> str:
                if not text:
                    return ""
                t = text.replace("\u00a0", " ")
                t = re.sub(r'(?m)^\s*(\d+(?:\.\d+)*\.)\s+', r'\1 ', t)
                t = _stitch_lonely_numbers_local(t)
                return t
            
            def normalize_annex_format_only(text: str) -> str:
                """
                Keeps existing numbering EXACTLY.
                Only fixes: NBSP, tabs, spacing after numbering, and lonely numbering lines.
                """
                if not text:
                    return ""

                t = text.replace("\u00a0", " ")
                # normalize spacing after existing numbering tokens
                t = re.sub(r'(?m)^\s*(\d+(?:\.\d+)*\.)\s+', r'\1 ', t)
                # stitch '1.' + next line -> '1. Title'
                t = _stitch_lonely_numbers_local(t)
                return t.strip()

            def _extract_full_annex_from_email(email_text: str, key: str, lang: str) -> str:
                if not email_text or not email_text.strip():
                    return ""

                lines = email_text.splitlines()
                patterns = [re.compile(pat, re.IGNORECASE) for pat in _annex_title_patterns_for_key(key, lang)]

                start_idx = None
                for i, line in enumerate(lines):
                    if any(p.match(line.strip()) for p in patterns):
                        start_idx = i
                        break
                if start_idx is None:
                    return ""

                next_title_re = re.compile(
                    r'^\s*(ANNEX\s*\d+\b|BIJLAGE\b|SCHEDULE\b)\s*(["“].+["”])?\s*$',
                    re.IGNORECASE
                )

                def _looks_like_heading(line: str) -> bool:
                    s = line.strip()
                    if not s:
                        return False
                    if next_title_re.match(s):
                        return len(s) < 80
                    return False

                end_idx = len(lines)
                for j in range(start_idx + 1, len(lines)):

                    # I stop if we hit the end of the attachment block
                    if lines[j].startswith("===== ATTACHMENT TEXT END"):
                        end_idx = j
                        break

                    # existing stop condition: next annex heading
                    if _looks_like_heading(lines[j]):
                        if j > start_idx + 2:
                            end_idx = j
                            break

                block = "\n".join(lines[start_idx:end_idx]).strip()
                head = "\n".join(block.splitlines()[:40]).lower()

                if lang == "nl":
                    if key in ("financieel_pricing", "financieel_facturering", "financieel_indexatie"):
                        if ("financi" not in head) and ("prijs" not in head) and ("factur" not in head):
                            return ""
                    if key == "governance_communicatie":
                        if ("governance" not in head) and ("communic" not in head):
                            return ""

                if len(block) < 2000:
                    return ""

                has_sections = len(re.findall(r'^\s*\d+(\.\d+)?\s*[\.\)]', block, flags=re.MULTILINE)) >= 3
                has_table = ("|" in block) or ("factureringstabel" in block.lower()) or ("prijsstelling" in block.lower())
                if not (has_sections or has_table):
                    return ""
                return block

            futures = {}
            direct_updates = {}
            # canonical keys we will actually run updates for
            keys_to_process = []
            if "financieel" in impacted_keys:
                keys_to_process.append("financieel")

            if "governance_communicatie" in impacted_keys:
                keys_to_process.append("governance_communicatie")

            if "diensten" in impacted_keys:
                keys_to_process.append("diensten")

            if "saas" in impacted_keys:
                keys_to_process.append("saas")

            if "implementatiediensten" in impacted_keys:
                keys_to_process.append("implementatiediensten")

            if not keys_to_process:
                print("[ANNEX DEBUG] keys_to_process is empty -> skip annex updates.")
            else:
                with ThreadPoolExecutor(max_workers=min(3, len(keys_to_process))) as ex:
                    for key in keys_to_process:

                        # -----------------------
                        # ORIGINAL ANNEX TEXT
                        # -----------------------
                        if key == "financieel":
                            # finance lives under subkeys; take any available one
                            original_annex = (
                                original_annex_by_key.get("financieel_pricing")
                                or original_annex_by_key.get("financieel_facturering")
                                or original_annex_by_key.get("financieel_indexatie")
                                or ""
                            )
                        else:
                            original_annex = original_annex_by_key.get(key, "")
                        
                        if key == "financieel":
                            if output_lang == "nl":
                                parts = [
                                    _get_delta("Bijlage Financieel Pricing Gewijzigd"),
                                    _get_delta("Bijlage Financieel Facturering Gewijzigd"),
                                    _get_delta("Bijlage Financieel Indexatie Gewijzigd"),
                                ]
                            else:
                                parts = [
                                    _get_delta("Schedule Finance Pricing Changed"),
                                    _get_delta("Schedule Finance Billing Changed"),
                                    _get_delta("Schedule Finance Indexation Changed"),
                                    _get_delta("Schedule Finance Changed"),  # fallback if you only have one
                                ]
                            email_delta = "\n\n".join(p for p in parts if p)
                        else:
                            email_field = key_to_email_field.get(key)
                            email_delta = _get_delta(email_field) if email_field else ""

                        # FAST SKIP (full annex exists in email)
                        full_from_email = _extract_full_annex_from_email(email_text, key, output_lang)
                        if full_from_email:
                            # I keep numbering as-is; only fix Word spacing/newlines
                            cleaned = normalize_annex_format_only(full_from_email)
                            direct_updates[key] = cleaned
                            print(f" FAST: Using full annex from email for {key} (len={len(cleaned)})")
                            continue
                        # LLM PATH (merge original annex + delta)
                        original_annex = self._stitch_lonely_numbers(original_annex)

                        futures[key] = ex.submit(
                            self._update_annex_with_email,
                            output_lang,
                            original_annex,
                            email_delta,
                            f"ANNEX UPDATE [{key}]",
                        )
                # finance (key == "financieel") writes into ONE field ("Bijlage Financieel Nieuw")
                # and governance/services into their own fields.
                # I dont renumber here. direct_updates already passed through _fix_word_number_lines()
                for key, updated_annex in direct_updates.items():
                    updated_annex = (updated_annex or "").strip()
                    if not updated_annex:
                        continue

                    # final safety formatting pass (keeps numbering, only fixes spacing/newlines)
                    updated_annex = _fix_word_number_lines(updated_annex)

                    if output_lang == "nl" and key == "financieel":
                        final_json["Bijlage Financieel Nieuw"] = updated_annex

                    elif output_lang == "nl" and key == "governance_communicatie":
                        final_json["Bijlage Governance & Communicatie Nieuw"] = updated_annex
                    
                    elif output_lang == "nl" and key == "saas":
                        final_json["Bijlage Software as a Service Nieuw"] = updated_annex
                    elif output_lang == "nl" and key == "implementatiediensten":
                        final_json["Bijlage Implementatiediensten Nieuw"] = updated_annex
                    elif output_lang == "nl" and key == "diensten":
                        final_json["Bijlage Diensten Nieuw"] = updated_annex

                    elif output_lang == "en" and key == "financieel":
                        final_json["Schedule Finance Updated"] = updated_annex

                    elif output_lang == "en" and key == "governance_communicatie":
                        final_json["Schedule Governance & Communication Updated"] = updated_annex

                    elif output_lang == "en" and key == "diensten":
                        final_json["Schedule Services Updated"] = updated_annex
                    elif output_lang == "en" and key == "saas":
                        final_json["Schedule Software as a Service Updated"] = updated_annex

                    elif output_lang == "en" and key == "implementatiediensten":
                        final_json["Schedule Implementation Services Updated"] = updated_annex

                for key, fut in futures.items():
                    updated_annex = (fut.result() or "").strip()

                    # print("[ANNEX DEBUG] RAW UPDATED HEAD:", key)
                    # print("\n".join(updated_annex.splitlines()[:40]))
                    # Keep numbering as-is; only fix spacing/newlines like Word/LLM artifacts
                    updated_annex = normalize_annex_format_only(updated_annex)
                    updated_annex = self._stitch_lonely_numbers(updated_annex)

                    if not updated_annex:
                        continue

                    if output_lang == "nl" and key == "financieel":
                        final_json["Bijlage Financieel Nieuw"] = updated_annex

                    elif output_lang == "nl" and key == "governance_communicatie":
                        final_json["Bijlage Governance & Communicatie Nieuw"] = updated_annex

                    elif output_lang == "en" and key == "financieel":
                        final_json["Schedule Finance Updated"] = updated_annex

                    elif output_lang == "en" and key == "governance_communicatie":
                        final_json["Schedule Governance & Communication Updated"] = updated_annex

                    elif output_lang == "en" and key == "diensten":
                        final_json["Schedule Services Updated"] = updated_annex
                    elif output_lang == "en" and key == "saas":
                        final_json["Schedule Software as a Service Updated"] = updated_annex

                    elif output_lang == "en" and key == "implementatiediensten":
                        final_json["Schedule Implementation Services Updated"] = updated_annex
                    elif output_lang == "nl" and key == "saas":
                        final_json["Bijlage Software as a Service Nieuw"] = updated_annex

                    elif output_lang == "nl" and key == "implementatiediensten":
                        final_json["Bijlage Implementatiediensten Nieuw"] = updated_annex

                    elif output_lang == "nl" and key == "diensten":
                        final_json["Bijlage Diensten Nieuw"] = updated_annex

                #  deterministic pricing updates based on Change Plan (NL + EN)
                plan = email_data.get("Change Plan") or email_data.get("Wijzigingsplan") or final_json.get("Change Plan") or final_json.get("Wijzigingsplan")
                # plan might be dict OR JSON string
                if isinstance(plan, str) and plan.strip().startswith("{"):
                    try:
                        plan = json.loads(plan)
                    except Exception:
                        plan = None

                if isinstance(plan, dict):
                    computations = plan.get("computations") or []
                    if isinstance(computations, list) and computations:

                        # Which field contains the UPDATED services annex?
                        services_updated_field = "Schedule Services Updated" if output_lang == "en" else "Bijlage Diensten Nieuw"

                        if services_updated_field in final_json and isinstance(final_json.get(services_updated_field), str):
                            # 1) compute missing total fee if possible
                            final_json[services_updated_field] = recompute_total_fee_if_missing(final_json[services_updated_field])

                            # 2) apply indexation percent if present
                            for c in computations:
                                if not isinstance(c, dict):
                                    continue
                                if c.get("action") == "apply_indexation_percent":
                                    pct = c.get("inputs", {}).get("percent")
                                    try:
                                        pct_dec = Decimal(str(pct))
                                    except Exception:
                                        continue
                                    final_json[services_updated_field] = apply_indexation_to_services_table(
                                        final_json[services_updated_field],
                                        pct_dec
                                    )

                lines = _build_wijzigingen_section_lines(final_json)
                if lines:
                    if output_lang == "nl":
                        final_json["Wijzigingen"] = "\n\n".join(lines)
                    else:
                        final_json["Changes Summary"] = "\n\n".join(lines)
           
                final_json["_lang"] = output_lang
                final_json["_mode"] = baseline_mode
                return {
                    "contract_pass": contract_data,
                    "email_pass": email_data,
                    "final": final_json,
                    "_lang": output_lang,
                    "_mode": baseline_mode,
                }

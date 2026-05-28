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

        if email_marker in full_text:
            before_email, email_text = full_text.split(email_marker, 1)
            email_text = email_text.strip()
        else:
            before_email = full_text

        # split amendment and contract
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

    @staticmethod
    def _stitch_lonely_numbers(text: str) -> str:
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

        amend_prompt = build_amendment_prompt(output_lang)   
        contract_prompt = build_contract_prompt(output_lang) 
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

            plan_clause = (
                table_plan.get("target_clause")
                if lang == "en"
                else table_plan.get("doel_artikel")
            ) or ""

            plan_section = (
                table_plan.get("target_section")
                if lang == "en"
                else table_plan.get("doel_sectie")
            ) or ""

            hint_clause = original_hint.get("target_clause") or ""
            hint_section = original_hint.get("target_section") or ""

            def _norm(v: str) -> str:
                return re.sub(r"\s+", " ", str(v or "").strip().lower())

           
            same_clause = _norm(plan_clause) == _norm(hint_clause)
            same_section = bool(plan_section and hint_section and _norm(plan_section) == _norm(hint_section))

            if not (same_clause or same_section):
                return table_plan

            table_type = str(table_plan.get("table_type") or table_plan.get("tabel_type") or "").lower()
            is_existing_update = table_type in {
                "original_shape",
                "originele_vorm",
                "contract_table_update",
                "existing_contract_table_update",
            }

            if not is_existing_update:
                return table_plan

            forced = dict(table_plan)
            original_headers = original_hint.get("headers") or []

            if lang == "en":
                forced["target_clause"] = forced.get("target_clause") or hint_clause
                forced["target_section"] = forced.get("target_section") or hint_section
                forced["table_type"] = "original_shape"
            else:
                forced["doel_artikel"] = forced.get("doel_artikel") or hint_clause
                forced["doel_sectie"] = forced.get("doel_sectie") or hint_section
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
                annex_index = cache["annex_index"] 
                print("[ANNEX DEBUG] keys in annex_index:", list(annex_index.keys()))
                for k, sl in annex_index.items():
                    print(
                        f"[ANNEX DEBUG] {k}: pages {sl.page_start+1}-{sl.page_end+1}, "
                        f"tables={len(sl.tables)}, text_len={len(sl.text)}"
                    )
                def _annex_lookup_key(k: str) -> str:
                    return k
                
                for k in impacted_keys:
                    lk = _annex_lookup_key(k)
                    if lk in annex_index:
                        sl = annex_index[lk]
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


        # STEP 3: build full updated annex text using LLM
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
                        if key == "financieel":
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
                if isinstance(plan, str) and plan.strip().startswith("{"):
                    try:
                        plan = json.loads(plan)
                    except Exception:
                        plan = None

                if isinstance(plan, dict):
                    computations = plan.get("computations") or []
                    if isinstance(computations, list) and computations:

                        # Which field contains the updated services annex?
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


template renderer
import re
from pathlib import Path
from typing import Dict, Optional
from datetime import datetime
import time
from docx.text.paragraph import Paragraph
from docx import Document
from docx.enum.text import WD_ALIGN_PARAGRAPH, WD_BREAK
from docx.shared import Pt
from docx.oxml.ns import qn
from docx.oxml import OxmlElement
from docx.table import _Cell, Table

from src.message_handler import handle_message
from src.llm_extractor.entity_definitions import ENTITY_MAPPING_NL, ENTITY_MAPPING_EN

NBSP = "\u00A0"
PLACEHOLDER_RE = re.compile(r"<<[^>]+>>")

def _style_run_calibri(run, size_pt: int, bold: bool = True):
    run.font.name = "Calibri"
    run.font.size = Pt(size_pt)
    run.bold = bold

def apply_calibri_style(run):
    run.font.name = "Calibri"
    run.font.size = Pt(10)

def _style_heading(paragraph, level: int):
    """
    level 1 (e.g. '1. PRIJSSTELLING')  -> bold, 10pt
    level 2 (e.g. '1.1. ...')          -> NOT bold, 10pt
    """
    for r in paragraph.runs:
        r.font.name = "Calibri"
        if r._element.rPr is not None and r._element.rPr.rFonts is not None:
            r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")

        r.font.size = Pt(10)
        r.bold = (level == 1)

    pf = paragraph.paragraph_format
    pf.space_before = Pt(0)
    pf.space_after = Pt(4)

def _apply_nl_header(doc: Document, data: dict) -> None:
    if (data.get("_lang") or "nl").lower() != "nl":
        return

    versie = (data.get("Versie Wijziging") or "").strip()
    heading_nr = (versie.split(".")[0] or "1") if versie else "1"
    # 1) Find and rebuild the heading line: CONTRACTWIJZIGING NR X
    target_texts = ["contractwijziging nr", "amendment nr"]
    heading_idx = None
    for i, p in enumerate(doc.paragraphs):
        txt = (p.text or "").strip().lower()
        if any(t in txt for t in target_texts):
            heading_idx = i
            break

    if heading_idx is None:
        return

    p0 = doc.paragraphs[heading_idx]
    p0.text = ""
    p0.runs[:] = []
    # C (20pt, bold)
    r_c = p0.add_run("C")
    _style_run_calibri(r_c, size_pt=20, bold=True)
    # ONTRACTWIJZIGING (14pt, bold)
    r_rest1 = p0.add_run("ONTRACTWIJZIGING ")
    _style_run_calibri(r_rest1, size_pt=14, bold=True)
    # N (20pt, bold)
    r_n = p0.add_run("N")
    _style_run_calibri(r_n, size_pt=20, bold=True)
    # R X (14pt, bold)
    r_rest2 = p0.add_run(f"R {heading_nr}")
    _style_run_calibri(r_rest2, size_pt=14, bold=True)

    # 2) Find the paragraphs "van de", "tussen", "en" 
    van_idx = None
    tussen_idx = None
    en_idx = None

    for i, p in enumerate(doc.paragraphs):
        txt = (p.text or "").strip().lower()
        if txt == "van de" and van_idx is None:
            van_idx = i
        elif txt == "tussen" and tussen_idx is None:
            tussen_idx = i
        elif txt == "en" and en_idx is None:
            en_idx = i

    # helper: next non-empty paragraph after index i
    def _next_nonempty_para(start_i: int) -> Optional[Paragraph]:
        j = start_i + 1
        while j < len(doc.paragraphs):
            if (doc.paragraphs[j].text or "").strip():
                return doc.paragraphs[j]
            j += 1
        return None
    # 3) FORCE "van de", "tussen", "en" to stay 11pt 
    for idx in (van_idx, tussen_idx, en_idx):
        if idx is None:
            continue
        p = doc.paragraphs[idx]
        for r in p.runs:
            r.font.name = "Calibri"
            r.font.size = Pt(11)
            r.bold = False

    # 4) Make ONLY the lines *between* them size 14 
    # line between "van de" and "tussen"  -> contract title
    if van_idx is not None:
        contract_para = _next_nonempty_para(van_idx)
        if contract_para is not None:
            for r in contract_para.runs:
                r.font.name = "Calibri"
                r.font.size = Pt(14)

    # line after "tussen" -> first party
    if tussen_idx is not None:
        party1_para = _next_nonempty_para(tussen_idx)
        if party1_para is not None:
            for r in party1_para.runs:
                r.font.name = "Calibri"
                r.font.size = Pt(14)

    # line after "en" -> second party
    if en_idx is not None:
        party2_para = _next_nonempty_para(en_idx)
        if party2_para is not None:
            for r in party2_para.runs:
                r.font.name = "Calibri"
                r.font.size = Pt(14)

def _split_signer(raw: str):
    if not raw:
        return "", ""

    s = raw.strip()

    # Preferred: "Name, Position"
    if "," in s:
        parts = [p.strip() for p in s.split(",", 1)]
        if len(parts) == 2:
            return parts[0], parts[1]

    # "Name - Position"
    if " - " in s:
        parts = [p.strip() for p in s.split(" - ", 1)]
        if len(parts) == 2:
            return parts[0], parts[1]

    # "Name (Position)"
    m = re.match(r"^(.*?)\s*\((.*?)\)\s*$", s)
    if m:
        return m.group(1).strip(), m.group(2).strip()

    # Fallback for titles without comma
    known_titles = [
        "CIO",
        "CEO",
        "CFO",
        "CTO",
        "COO",
        "Head of IT Procurement",
        "Manager Business Services Procurement",
        "Contract Manager",
        "Procurement Manager",
    ]
    for title in known_titles:
        if s.endswith(title):
            name = s[: -len(title)].strip(" ,-/")
            return name, title

    return s, ""
def _apply_en_signatures(doc, data: dict):
    if (data.get("_lang") or "nl").lower() != "en":
        return

    nn1_raw = data.get("Signer NN 1", "") or ""
    nn2_raw = data.get("Signer NN 2", "") or ""

    nn1_name, nn1_fun = _split_signer(nn1_raw)
    nn2_name, nn2_fun = _split_signer(nn2_raw)

    if not (nn1_name or nn2_name):
        return

    for table in doc.tables:
        has_nn_header = any(
            len(row.cells) >= 2
            and row.cells[0].text.strip() == "NN"
            and row.cells[1].text.strip().startswith("Supplier")
            for row in table.rows
        )
        if not has_nn_header:
            continue

        nn_name_cells = []
        nn_func_cells = []

        for row in table.rows:
            if len(row.cells) < 2:
                continue
            left = row.cells[0].text.strip()
            right = row.cells[1].text.strip()

            if left.startswith("Name:") and right.startswith("Name:"):
                nn_name_cells.append(row.cells[0])
            if left.startswith("Position:") and right.startswith("Position:"):
                nn_func_cells.append(row.cells[0])

        if nn1_name and len(nn_name_cells) >= 1:
            nn_name_cells[0].text = f"Name: {nn1_name}"
        if nn1_fun and len(nn_func_cells) >= 1:
            nn_func_cells[0].text = f"Position: {nn1_fun}"

        if nn2_name and len(nn_name_cells) >= 2:
            nn_name_cells[1].text = f"Name: {nn2_name}"
        if nn2_fun and len(nn_func_cells) >= 2:
            nn_func_cells[1].text = f"Position: {nn2_fun}"

        for row in table.rows:
            for cell in row.cells:
                for p in cell.paragraphs:
                    for r in p.runs:
                        r.font.name = "Calibri"
                        r.font.size = Pt(10)
        break
def _apply_nl_signatures(doc, data: dict):
    if (data.get("_lang") or "nl").lower() != "nl":
        return

    nn1_raw = data.get("Ondertekenaar NN 1", "") or ""
    nn2_raw = data.get("Ondertekenaar NN 2", "") or ""

    nn1_name, nn1_fun = _split_signer(nn1_raw)
    nn2_name, nn2_fun = _split_signer(nn2_raw)

    if not (nn1_name or nn2_name):
        return  # nothing to fill

    for table in doc.tables:
        has_nn_header = any(
            len(row.cells) >= 2
            and row.cells[0].text.strip() == "NN"
            and row.cells[1].text.strip().startswith("Leverancier")
            for row in table.rows
        )
        if not has_nn_header:
            continue

        nn_name_cells = []
        nn_func_cells = []

        for row in table.rows:
            if len(row.cells) < 2:
                continue
            left = row.cells[0].text.strip()
            right = row.cells[1].text.strip()

            if left.startswith("Naam:") and right.startswith("Naam:"):
                nn_name_cells.append(row.cells[0])
            if left.startswith("Functie:") and right.startswith("Functie:"):
                nn_func_cells.append(row.cells[0])

        if nn1_name and len(nn_name_cells) >= 1:
            nn_name_cells[0].text = f"Naam: {nn1_name}"
        if nn1_fun and len(nn_func_cells) >= 1:
            nn_func_cells[0].text = f"Functie: {nn1_fun}"

        if nn2_name and len(nn_name_cells) >= 2:
            nn_name_cells[1].text = f"Naam: {nn2_name}"
        if nn2_fun and len(nn_func_cells) >= 2:
            nn_func_cells[1].text = f"Functie: {nn2_fun}"

        # style table text: size 10, keep Calibri (Body)
        for row in table.rows:
            for cell in row.cells:
                for p in cell.paragraphs:
                    for r in p.runs:
                        r.font.name = "Calibri"
                        r.font.size = Pt(10)


        break

def _style_table(table: Table):
    for row_idx, row in enumerate(table.rows):
        for cell in row.cells:
            for p in cell.paragraphs:
                for r in p.runs:
                    r.font.name = "Calibri"
                    r.font.size = Pt(10)
                    if row_idx == 0:
                        r.bold = True
            cell.vertical_alignment = 1  # CENTER
# -------------------------------------------------------------------
# STYLING HELPERS
# -------------------------------------------------------------------
def _apply_full_grid_borders(table):
    """
    Force a full grid (all borders) on a table, regardless of style.
    """
    tbl = table._element
    tbl_pr = tbl.tblPr
    if tbl_pr is None:
        tbl_pr = OxmlElement("w:tblPr")
        tbl.append(tbl_pr)

    # remove any existing borders
    borders = tbl_pr.find(qn("w:tblBorders"))
    if borders is not None:
        tbl_pr.remove(borders)

    borders = OxmlElement("w:tblBorders")

    for side in ("top", "left", "bottom", "right", "insideH", "insideV"):
        elem = OxmlElement(f"w:{side}")
        elem.set(qn("w:val"), "single")   # single line
        elem.set(qn("w:sz"), "4")         # thickness
        elem.set(qn("w:space"), "0")
        elem.set(qn("w:color"), "auto")
        borders.append(elem)

    tbl_pr.append(borders)

def apply_calibri_style_to_paragraph(paragraph):
    for run in paragraph.runs:
        apply_calibri_style(run)

def _is_number_like(v: Optional[str]) -> bool:
    return bool(v) and bool(re.match(r"^\d+(\.\d+)?$", str(v).strip()))

def bold_terms(paragraph, terms=("OVEREENKOMST", "CONTRACTWIJZIGING", "NR")):
    for run in paragraph.runs:
        for t in terms:
            if t in run.text:
                run.bold = True
                if t == "CONTRACTWIJZIGING":
                    run.font.size = Pt(14)

def clear_highlight(paragraph):
    for run in paragraph.runs:
        if run.font.highlight_color:
            run.font.highlight_color = None

def set_tab_stops(paragraph, position_pt: int = 144):
    """
    Right tab stop for Versie/Datum/Contractnummer paragraphs.
    """
    p_pr = paragraph._element.get_or_add_pPr()

    tabs = p_pr.find(qn("w:tabs"))
    if tabs is not None:
        p_pr.remove(tabs)

    tabs = OxmlElement("w:tabs")
    tab = OxmlElement("w:tab")

    tab.set(qn("w:val"), "right")
    tab.set(qn("w:pos"), str(position_pt * 20))

    tabs.append(tab)
    p_pr.append(tabs)

def update_version_label_paragraphs(doc, versie_val: str, data: Dict[str, str]):
    for para in doc.paragraphs:
        raw = para.text
        text = raw.strip().lower()

        if not text.startswith(("versie", "datum", "contractnummer", "version", "date", "contract number")):
            continue
        if ":" not in raw:
            continue

        label_part = raw.split(":", 1)[0]
        label_lower = label_part.strip().lower()

        if "versie" in label_lower or "version" in label_lower:
            value = versie_val
        elif "datum" in label_lower or "date" in label_lower:
            value = (
                data.get("Document Date")
                or data.get("Amendment Date")
                or datetime.today().strftime("%d-%m-%Y")
            )
        elif "contractnummer" in label_lower or "contract number" in label_lower:
            value = (data.get("Contract Number") or data.get("Contractnummer") or "")
        else:
            continue

        para.text = ""
        set_tab_stops(para, position_pt=288)

        run_label = para.add_run(label_part + ":")
        apply_calibri_style(run_label)

        run_tab = para.add_run("\t")
        apply_calibri_style(run_tab)

        run_val = para.add_run(value)
        apply_calibri_style(run_val)
# -------------------------------------------------------------------
# PLACEHOLDER MAPPING + REPLACEMENT
# -------------------------------------------------------------------
def _build_placeholder_mapping(data: Dict[str, Optional[str]], lang: str) -> Dict[str, str]:
    """
    Build mapping: "<<TOKEN>>" -> value using ENTITY_MAPPING and generic placeholders.
    """
    mapping: Dict[str, str] = {}
    entity_map = ENTITY_MAPPING_EN if lang == "en" else ENTITY_MAPPING_NL

    # From entity mappings (e.g. "NN Entiteit" -> "NN_ENTITY" -> "<<NN_ENTITY>>")
    for entity_key, token in entity_map.items():
        val = data.get(entity_key)
        if isinstance(val, str):
            val = val.strip()
        if val:
            mapping[f"<<{token}>>"] = val
            mapping[f"<< {token}>>"] = val  # tolerate an extra space

    # Generic / explicit placeholders
    today = datetime.today().strftime("%d-%m-%Y")

    document_date = (
        data.get("Document Date")
        or data.get("Amendment Date")
        or today
    )

    agreement_date = (
        data.get("Agreement Date")
        or data.get("Datum Overeenkomst")
        or ""
    )

    contractnummer = (data.get("Contract Number") or data.get("Contractnummer") or "")
    ingangsdatum = (data.get("Effective Date") or data.get("Ingangsdatum") or "")

    mapping["<<AMENDMENT_DATE>>"] = document_date
    mapping["<<datum>>"] = document_date
    mapping["<<DATE>>"] = document_date
    mapping["<<AGREEMENT_DATE>>"] = agreement_date
    mapping["<<datum_overeenkomst>>"] = agreement_date
    mapping["<<nummer>>"] = contractnummer
    mapping["<<INGANGSDATUM>>"] = ingangsdatum

    # EN defaults
    mapping.setdefault("<<XXX_NR>>", "1")
    mapping.setdefault("<< XXX_NR>>", "1")  # tolerate space

    # Make sure contract number token is filled even if ENTITY_MAPPING missed it
    cn = (data.get("Contract Number") or data.get("Contractnummer") or "").strip()
    if cn:
        mapping["<<CONTRACT_NUMBER>>"] = cn
        mapping["<< CONTRACT_NUMBER>>"] = cn
    
    mapping["<<SIGNER_NN_1>>"] = (data.get("Signer NN 1") or "").strip()
    mapping["<< SIGNER_NN_1>>"] = mapping["<<SIGNER_NN_1>>"]
    mapping["<<SIGNER_NN_2>>"] = (data.get("Signer NN 2") or "").strip()
    mapping["<< SIGNER_NN_2>>"] = mapping["<<SIGNER_NN_2>>"]

    return mapping

def _replace_in_paragraph_runs(para: Paragraph, mapping: Dict[str, str]) -> bool:
    changed = False
    for run in para.runs:
        old = run.text
        new = _replace_placeholders_in_text(old, mapping)
        if new != old:
            run.text = new
            changed = True
    return changed

def _replace_placeholders_in_text(text: str, mapping: Dict[str, str]) -> str:
    if not text:
        return text

    new = text
    # Simple string replace for all known placeholders
    for ph, val in mapping.items():
        new = new.replace(ph, val)

    # Remove any leftover "<<...>>" placeholders (instructions etc.)
    new = PLACEHOLDER_RE.sub("", new)
    return new

def _replace_placeholders_in_document(doc: Document, mapping: Dict[str, str], lang: str):
    # Body paragraphs
    for para in doc.paragraphs:
        changed = _replace_in_paragraph_runs(para, mapping)

        if ("<<" in (para.text or "")) and PLACEHOLDER_RE.search(para.text or ""):
            old = para.text
            new = _replace_placeholders_in_text(old, mapping)
            if new != old:
                para.text = new
                changed = True

        if changed:
            clear_highlight(para)
            apply_calibri_style_to_paragraph(para)
            clear_highlight(para)

    # Tables
    for table in doc.tables:
        for row in table.rows:
            for cell in row.cells:
                for para in cell.paragraphs:
                    changed = _replace_in_paragraph_runs(para, mapping)

                    if ("<<" in (para.text or "")) and PLACEHOLDER_RE.search(para.text or ""):
                        old = para.text
                        new = _replace_placeholders_in_text(old, mapping)
                        if new != old:
                            para.text = new
                            changed = True

                    if changed:
                        clear_highlight(para)
                        apply_calibri_style_to_paragraph(para)
                        clear_highlight(para)
# -------------------------------------------------------------------
# TABLE HELPERS (FOR ANNEXES)
# -------------------------------------------------------------------
ZERO_WIDTH = ["\u200b", "\u200c", "\u200d", "\ufeff", "\u00ad"]  # zwsp, zwnj, zwj, bom, soft hyphen

def _clean_cell_text_raw(t: str) -> str:
    if not t:
        return ""

    # remove invisible break chars
    for z in ZERO_WIDTH:
        t = t.replace(z, "")

    # normalize linebreaks
    t = t.replace("\r\n", "\n").replace("\r", "\n")
    # join intra-word newlines: "Functi\ne" -> "Functie"
    t = re.sub(r"(?<=\w)\n(?=\w)", "", t)

    # collapse many newlines/spaces
    t = re.sub(r"\n{3,}", "\n\n", t)
    t = re.sub(r"[ \t]{2,}", " ", t)

    return t.strip()

def _set_cell_text_with_bullets(cell: _Cell, text: str):
    text = _clean_cell_text_raw(text)

    if "•" not in text:
        cell.text = text
        return

    parts = [p.strip() for p in text.split("•")]
    lead = parts[0]
    bullets = [p for p in parts[1:] if p]

    cell.text = ""

    p0 = cell.paragraphs[0]
    r0 = p0.add_run(lead)
    r0.font.name = "Calibri"
    r0.font.size = Pt(10)
    r0.bold = False

    for b in bullets:
        p = cell.add_paragraph()
        try:
            p.style = "List Bullet"
            run = p.add_run(b)
        except Exception:
            run = p.add_run("• " + b)

        run.font.name = "Calibri"
        run.font.size = Pt(10)
        run.bold = False

def _find_master_table(doc: Document, marker: str = "Licentie omschrijving") -> Optional[Table]:
    """
    Find the 'master' table whose first cell contains a marker text,
    and use its style / structure as reference.
    Put such a hidden table in the .docx template.
    """
    for table in doc.tables:
        try:
            if marker.lower() in table.cell(0, 0).text.lower():
                return table
        except IndexError:
            continue
    return None

def _build_table_from_pipe_block(
    document: Document,
    pipe_lines: list[str],
    master_table: Table | None,
) -> Table | None:

    lines = [ln.strip() for ln in pipe_lines if ln.strip()]
    if len(lines) < 2:
        return None

    header_line = lines[0]
    data_lines = lines[2:] if len(lines) > 2 else []

    header_cells = [c.strip() for c in header_line.split("|")[1:-1]]
    n_cols = len(header_cells)
    if n_cols == 0:
        return None

    n_rows = 1 + len(data_lines)
    table = document.add_table(rows=n_rows, cols=n_cols)

    if master_table is not None:
        table.style = master_table.style
    else:
        try:
            table.style = "Table Grid"
        except KeyError:
            pass  # ignore if style not present

    # force full borders regardless of style
    _apply_full_grid_borders(table)

    # fill header
    for c_idx, text in enumerate(header_cells):
        table.cell(0, c_idx).text = _clean_cell_text_raw(text)


    # fill data rows...
    for r_offset, line in enumerate(data_lines, start=1):
        cells = [c.strip() for c in line.split("|")[1:-1]]
        if len(cells) < n_cols:
            cells += [""] * (n_cols - len(cells))
        elif len(cells) > n_cols:
            cells = cells[:n_cols]
        for c_idx, text in enumerate(cells):
            _set_cell_text_with_bullets(table.cell(r_offset, c_idx), text)
    return table

def _insert_page_break(document: Document):
    paragraph = document.add_paragraph()
    run = paragraph.add_run()
    run.add_break(WD_BREAK.PAGE)

def _insert_annex_block(document: Document, annex_number: int, title: str, body: str):

    # ---------------------------
    # Local helpers
    # ---------------------------
    def _looks_like_address_line(t: str) -> bool:
        tl = (t or "").strip().lower()
        # NL address-ish keywords
        if re.search(r"\b(postbus|t\.n\.v\.|den haag|amersfoort|rotterdam|utrecht|eindhoven|postadres)\b", tl):
            return True
        # Postcode like 1234 AB or 1234AB
        if re.search(r"\b\d{4}\s?[A-Z]{2}\b", (t or "").strip()):
            return True
        # If line contains digits and typical address words
        if re.search(r"\b\d+\b", (t or "").strip()) and re.search(
            r"\b(straat|laan|weg|plein|gracht|postbus|nr\.|nummer)\b", tl
        ):
            return True
        return False

    def _is_short_allcaps_heading(t: str) -> bool:
        """
        Decide if ALL-CAPS line is a *real* heading:
        - no digits (prevents '2509 DEN HAAG')
        - not address-like
        - short enough
        - either multiple words or long enough single word
        """
        t = (t or "").strip()
        if not t:
            return False
        if not t.isupper():
            return False
        if any(ch.isdigit() for ch in t):
            return False
        if _looks_like_address_line(t):
            return False
        if len(t) > 60:
            return False

        words = t.split()
        # avoid single short shouty words like "NN" becoming a header
        if len(words) == 1 and len(t) < 12:
            return False
        return True

    def _looks_like_table_line(t: str) -> bool:
        st = (t or "").strip()
        # pipe table
        if st.startswith("|") and st.endswith("|"):
            return True
        # tab-separated table row (common in the extracted text)
        if st.count("\t") >= 2:
            return True
        return False
    # ---------------------------
    # Page break between annexes
    # ---------------------------
    if annex_number > 1:
        _insert_page_break(document)
    # ---------------------------
    # Annex header: ANNEX X
    # ---------------------------
    p_ann = document.add_paragraph()
    p_ann.alignment = WD_ALIGN_PARAGRAPH.CENTER
    r_ann = p_ann.add_run(f"ANNEX {annex_number}")
    r_ann.font.name = "Calibri"
    if r_ann._element.rPr is not None and r_ann._element.rPr.rFonts is not None:
        r_ann._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
    r_ann.font.size = Pt(14)
    r_ann.bold = True
    p_ann.paragraph_format.space_before = Pt(0)
    p_ann.paragraph_format.space_after = Pt(3)
    
    # Annex title line
    p_title = document.add_paragraph()
    p_title.alignment = WD_ALIGN_PARAGRAPH.CENTER
    r_title = p_title.add_run(title)
    r_title.font.name = "Calibri"
    if r_title._element.rPr is not None and r_title._element.rPr.rFonts is not None:
        r_title._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
    r_title.font.size = Pt(14)
    r_title.bold = True
    p_title.paragraph_format.space_before = Pt(0)
    p_title.paragraph_format.space_after = Pt(10)
   
    # Body render
    body = body or ""

    lines = body.splitlines()
    i = 0
    n = len(lines)

    master_table = _find_master_table(document)

    while i < n:
        line = lines[i]
        stripped = (line or "").strip()
        # ---------------------------
        # Pipe table block
        if stripped.startswith("|") and stripped.endswith("|"):
            pipe_block = []
            while i < n:
                s2 = (lines[i] or "").strip()
                if not (s2.startswith("|") and s2.endswith("|")):
                    break
                pipe_block.append(lines[i])
                i += 1

            tbl = _build_table_from_pipe_block(document, pipe_block, master_table)

            if tbl is not None:
                _style_table(tbl)
                # Force Calibri 10 in table
                for row in tbl.rows:
                    for cell in row.cells:
                        for p in cell.paragraphs:
                            for r in p.runs:
                                r.font.name = "Calibri"
                                if r._element.rPr is not None and r._element.rPr.rFonts is not None:
                                    r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
                                r.font.size = Pt(10)

            # small spacing after table
            p_sp = document.add_paragraph("")
            p_sp.paragraph_format.space_before = Pt(2)
            p_sp.paragraph_format.space_after = Pt(6)
            continue
        # ---------------------------
        # Blank line handling
        if not stripped:
            # keep at most one blank paragraph for readability
            prev = (lines[i - 1].strip() if i > 0 else "")
            if prev:
                p_blank = document.add_paragraph("")
                p_blank.paragraph_format.space_before = Pt(0)
                p_blank.paragraph_format.space_after = Pt(6)
            i += 1
            continue
      
        # Normal paragraph
        p = document.add_paragraph()
        r = p.add_run(stripped)
        r.font.name = "Calibri"
        if r._element.rPr is not None and r._element.rPr.rFonts is not None:
            r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
        r.font.size = Pt(10)
        r.bold = False

        p.paragraph_format.space_before = Pt(0)
        p.paragraph_format.space_after = Pt(4)

        text = stripped
        # ---------------------------
        # Heading/subheading styling
        # Major section: "2. TITLE"
        # Top-level: "1. TITLE"
        if re.match(r"^\d+\.\s+\S", text) and not re.match(r"^\d+\.\d+", text):
            _style_heading(p, level=1)

        # Sub-level: "1.1." / "1.1.1." etc
        elif re.match(r"^\d+(?:\.\d+)+\.\s*\S", text) or re.match(r"^\d+(?:\.\d+)+\s+\S", text):
            _style_heading(p, level=2)
        i += 1

def normalize_annex_numbering(text: str) -> str:
    """
    Deterministically enforces:
    1. Top-level sections: 1., 2., 3.
    2. Subsections: X.1, X.2, ...
    3. Unlimited depth: X.Y.Z
    4. No dependency on caps, language, or wording
    """

    lines = [l.rstrip() for l in text.splitlines()]
    out = []

    section = 0
    subsection_stack = []

    for line in lines:
        stripped = line.strip()

        if not stripped:
            out.append("")
            continue

        # TOP LEVEL: "1. TITLE"
        if re.match(r"^\d+\.\s+", stripped):
            section += 1
            subsection_stack = []
            title = re.sub(r"^\d+\.\s+", "", stripped)
            out.append(f"{section}. {title}")
            continue

        # SUBSECTION: "1.1", "1.1.1", etc.
        if re.match(r"^\d+(\.\d+)+\s+", stripped):
            depth = stripped.count(".")
            while len(subsection_stack) < depth:
                subsection_stack.append(0)
            subsection_stack[depth - 1] += 1
            subsection_stack = subsection_stack[:depth]

            num = ".".join([str(section)] + [str(n) for n in subsection_stack])
            title = re.sub(r"^\d+(\.\d+)+\s+", "", stripped)
            out.append(f"{num} {title}")
            continue

        # NORMAL PARAGRAPH
        out.append(stripped)

    return "\n".join(out)

def _clean_annex_body(text: str) -> str:
    """
    Remove duplicate ANNEX / BIJLAGE headers and markdown headings
    from annex body before rendering.
    """
    if not text:
        return text

    lines = text.splitlines()
    cleaned = []

    for line in lines:
        l = line.strip()

        # Remove ANNEX headers
        if re.match(r"^ANNEX\s+\d+", l, re.IGNORECASE):
            continue
        # Remove BIJLAGE headers (any variant)
        if re.match(r'^BIJLAGE\s+["“].+["”]', l, re.IGNORECASE):
            continue
        # Remove SCHEDULE headers inside body (since renderer already adds them)
        if re.match(r"^SCHEDULE\s+['\"“].+['\"”]", l, re.IGNORECASE):
            continue

        # Remove markdown-style headers
        if l.startswith(("###", "####", "#####")):
            continue

        cleaned.append(line)

    # Trim leading empty lines
    while cleaned and not cleaned[0].strip():
        cleaned.pop(0)

    return "\n".join(cleaned)

def _insert_annexes_from_data(doc: Document, data: Dict[str, Optional[str]]):
    lang = (data.get("_lang") or "nl").lower()
    annex_number = 1

    # ---------------- EN path ----------------
    if lang == "en":
        ordered = [
            ("Schedule Services Updated", 'SCHEDULE "SERVICES" (UPDATED)'),
            ("Schedule Finance Updated", 'SCHEDULE "FINANCE" (UPDATED)'),
            ("Schedule Governance & Communication Updated", 'SCHEDULE "GOVERNANCE & COMMUNICATION" (UPDATED)'),
        ]

        for key, title in ordered:
            value = data.get(key)
            if not isinstance(value, str) or not value.strip():
                continue

            value = value.strip()
            if value.startswith("```"):
                value = "\n".join(value.splitlines()[1:])
            if value.endswith("```"):
                value = "\n".join(value.splitlines()[:-1])

            # DEBUG
            # print(f"\n[ANNEX DEBUG] key={key} title={title}")
            # print("[ANNEX DEBUG] BEFORE clean len=", len(value))
            # print("[ANNEX DEBUG] BEFORE clean preview:\n", value[:800])

            clean_body = _clean_annex_body(value)  # ✅ clean here

            # print("[ANNEX DEBUG] AFTER clean len=", len(clean_body))
            # print("[ANNEX DEBUG] AFTER clean preview:\n", clean_body[:800])

            if annex_number == 1:
                _insert_page_break(doc)

            _insert_annex_block(doc, annex_number, title, clean_body.strip())
            annex_number += 1

        return

    # ---------------- NL path ----------------
    ALLOWED_NL_ANNEX_KEYS = {
        "Bijlage Financieel Nieuw",
        "Bijlage Governance & Communicatie Nieuw",
        "Bijlage Software as a Service Nieuw",
        "Bijlage Implementatiediensten Nieuw",
        "Bijlage Diensten Nieuw",
    }

    for key in sorted(data.keys()):
        if key not in ALLOWED_NL_ANNEX_KEYS:
            continue

        value = data.get(key)
        if not isinstance(value, str) or not value.strip():
            continue

        title_base = (
            key.replace("Bijlage ", "")
            .replace(" Nieuw", "")
            .replace(" Definitief", "")
            .upper()
        )
        if annex_number == 1:
            _insert_page_break(doc)

        clean_body = _clean_annex_body(value)

        _insert_annex_block(
            doc,
            annex_number,
            f'BIJLAGE "{title_base}" (GEWIJZIGD)',
            clean_body.strip(),
        )
        annex_number += 1

def _delete_paragraph(paragraph: Paragraph) -> None:
    """
    Remove a paragraph from the document.
    Works both in body and in table cells.
    """
    p = paragraph._element
    parent = p.getparent()
    if parent is not None:
        parent.remove(p)

def _insert_paragraph_after(paragraph: Paragraph, text: str = "") -> Paragraph:
    """
    Insert a new paragraph *after* the given one and return it.
    """
    new_p = OxmlElement("w:p")
    paragraph._p.addnext(new_p)
    new_para = Paragraph(new_p, paragraph._parent)
    if text:
        run = new_para.add_run(text)
        apply_calibri_style(run)
    return new_para
def _compute_annex_numbers(data: Dict[str, Optional[str]]) -> Dict[str, int]:
    """
    Returns a mapping like:
        {"Financiën": 1, "Governance & Communicatie": 2, ...}
    using the SAME logic as _insert_annexes_from_data
    (only non-empty '* Nieuw' / '* Definitief' fields).
    """
    annex_number = 1
    result: Dict[str, int] = {}

    for key in sorted(data.keys()):
        if not key.startswith("Bijlage "):
            continue
        if not (key.endswith(" Nieuw") or key.endswith(" Definitief")):
            continue

        value = data.get(key)
        if not isinstance(value, str) or not value.strip():
            # I skip empty annexes – they are not inserted 
            continue

        title_base = (
            key.replace("Bijlage ", "")
               .replace(" Nieuw", "")
               .replace(" Definitief", "")
               .strip()
        )
        if key == "Schedule Finance Updated":
            display_name = "Finance"

        # Normalise internal names → user-visible bijlage names
        if key == "Bijlage Financieel Nieuw":
            display_name = "Financiën"
        elif "Governance & Communicatie" in key:
            display_name = "Governance & Communicatie"
        else:
            display_name = title_base

        if display_name not in result:
            result[display_name] = annex_number
            annex_number += 1

    return result

def _build_wijzigingen_section_lines(data: Dict[str, Optional[str]]) -> list[str]:
    lines: list[str] = []

    lang = (data.get("_lang") or "nl").lower()

    # EN: simple insertion from Changes Summary
    if lang == "en":
        lines = []

        services_updated = (data.get("Schedule Services Updated") or "").strip()
        finance_updated = (data.get("Schedule Finance Updated") or "").strip()
        ext_years = (data.get("Extension Years") or "").strip()
        ext_months = (data.get("Extension Months") or "").strip()
        budget = (data.get("Budget Increase Amount") or "").strip()
        end_date = (data.get("End Date") or "").strip()

        if services_updated or finance_updated:
            lines.append("2.2. Clause 4.1 of the agreement is extended with the following clause:")

            table_or_text = services_updated or finance_updated
            for line in table_or_text.splitlines():
                if line.strip():
                    lines.append(line.strip())

        next_no = 3

        if budget:
            lines.append(
                f"2.{next_no}. The budget for the period of the extension is capped at EUR {budget} and should not be exceeded without prior written approval of NN."
            )
            next_no += 1

        if ext_years and end_date:
            lines.append(
                f"2.{next_no}. The term of the Agreement will be extended with {ext_years} year(s) and will therefore end on {end_date}."
            )
        elif ext_months and end_date:
            lines.append(
                f"2.{next_no}. The term of the Agreement will be extended with {ext_months} months and will therefore end on {end_date}."
            )
        elif end_date:
            lines.append(
                f"2.{next_no}. The term of the Agreement is extended and will therefore end on {end_date}."
            )

        return lines

    """
    Build the concrete text lines for 2.2, 2.3, ... based on:
      - data["Ingangsdatum"]
      - which "* Nieuw" annex fields are non-empty
      - annex numbering from _compute_annex_numbers(data)
    """
    lines: list[str] = []

    ingangsdatum = (data.get("Ingangsdatum") or "").strip()

    # 1) 2.2: go-live date from Implementatiediensten
    current_number = 2
    if ingangsdatum:
        lines.append(
            f"2.{current_number}. Artikel 1.1 van de bijlage “Implementatiediensten” krijgt een andere startdatum. "
            f"De zin over de startdatum zal daarbij luiden als volgt: “De go-live datum is op {ingangsdatum}.”"
        )
        current_number += 1

    # 2) Determine which bijlagen are actually replaced
    annex_numbers = _compute_annex_numbers(data)

    changed_bijlagen: set[str] = set()

    # Financial annex → "Financiën"
    if (data.get("Bijlage Financieel Nieuw") or "").strip():
        changed_bijlagen.add("Financiën")

    # Governance & Communicatie
    if (data.get("Bijlage Governance & Communicatie Nieuw") or "").strip():
        changed_bijlagen.add("Governance & Communicatie")

    # Order by annex number so text (Annex N) matches attachment order
    for bijlage_name in sorted(
        changed_bijlagen, key=lambda name: annex_numbers.get(name, 999)
    ):
        annex_no = annex_numbers.get(bijlage_name, 1)
        lines.append(
            f"2.{current_number}. Bijlage “{bijlage_name}” bij de Overeenkomst wordt in zijn geheel vervangen "
            f"door een nieuwe versie van die Bijlage, die aan deze Contractwijziging is gehecht als Annex {annex_no}."
        )
        current_number += 1

    return lines

def _apply_wijzigingen_section(doc: Document, data: Dict[str, Optional[str]]) -> None:
    """
    Replace the language-specific placeholder with concrete lines.

    NL template uses: <<WIJZIGINGEN_BLOCK>>
    EN template uses: <<AMENDMENTS_BLOCK>>

    First use extracted text from:
      - NL: data["Wijzigingen"]
      - EN: data["Changes Summary"]

    If empty, fall back to deterministic generated lines from
    _build_wijzigingen_section_lines(data).
    """
    lang = (data.get("_lang") or "nl").lower()
    placeholder = "<<AMENDMENTS_BLOCK>>" if lang == "en" else "<<WIJZIGINGEN_BLOCK>>"

    if lang == "en":
        raw_block = (data.get("Changes Summary") or "").strip()
    else:
        raw_block = (data.get("Wijzigingen") or "").strip()

    if raw_block:
        new_lines = [line.strip() for line in raw_block.splitlines() if line.strip()]
    else:
        new_lines = _build_wijzigingen_section_lines(data)

    wijz_block_para: Optional[Paragraph] = None
    for p in doc.paragraphs:
        if placeholder in (p.text or ""):
            wijz_block_para = p
            break

    if wijz_block_para is None:
        return

    if not new_lines:
        _delete_paragraph(wijz_block_para)
        return

    last = wijz_block_para
    for line in new_lines:
        last = _insert_paragraph_after(last, line)
        apply_calibri_style_to_paragraph(last)

    _delete_paragraph(wijz_block_para)


    # print("[WIJZ DEBUG]  Inserted lines and removed placeholder.")
    # print("[WIJZ DEBUG] === _apply_wijzigingen_section END ===")

def _apply_en_frontpage(doc: Document, data: Dict[str, Optional[str]]) -> None:
    if (data.get("_lang") or "nl").lower() != "en":
        return

    def _next_nonempty_idx(start_i: int) -> Optional[int]:
        j = start_i + 1
        while j < len(doc.paragraphs):
            if (doc.paragraphs[j].text or "").strip():
                return j
            j += 1
        return None

    def _prev_nonempty_idx(start_i: int) -> Optional[int]:
        j = start_i - 1
        while j >= 0:
            if (doc.paragraphs[j].text or "").strip():
                return j
            j -= 1
        return None

    def _set_para_text_single_run(p: Paragraph, text: str, size: int, bold: bool, align_left: bool = True):
        p.text = ""
        r = p.add_run(text)
        r.font.name = "Calibri"
        if r._element.rPr is not None and r._element.rPr.rFonts is not None:
            r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
        r.font.size = Pt(size)
        r.bold = bold
        if align_left:
            p.alignment = WD_ALIGN_PARAGRAPH.LEFT

    def _set_frame_line(p: Paragraph, ref: Paragraph):
        p.text = ""
        r = p.add_run(frame)
        r.font.name = "Calibri"
        if r._element.rPr is not None and r._element.rPr.rFonts is not None:
            r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
        r.font.size = Pt(10)
        r.bold = False

        # align exactly like the Version/Date/Contract lines
        p.alignment = WD_ALIGN_PARAGRAPH.LEFT
        p.paragraph_format.left_indent = ref.paragraph_format.left_indent
        p.paragraph_format.first_line_indent = ref.paragraph_format.first_line_indent
        p.paragraph_format.space_before = Pt(0)
        p.paragraph_format.space_after = Pt(0)

    # AMENDMENT <<XXX_NR>>  -> AMENDMENT {nr} (14 bold, LEFT)
    amend_nr = (
        (data.get("Amendment Version") or data.get("Versie Wijziging") or "1.0").strip()
    )
    heading_idx = None
    for i, p in enumerate(doc.paragraphs):
        if (p.text or "").strip().upper().startswith("AMENDMENT"):
            heading_idx = i
            break
    if heading_idx is not None:
        _set_para_text_single_run(doc.paragraphs[heading_idx], f"AMENDMENT {amend_nr}", 14, True, True)

    # "<<TITLE>> AGREEMENT" -> 2 lines: {TITLE} (bold 14), "AGREEMENT" (bold 14) and LEFT
    title_val = (data.get("Agreement Title") or "").strip()

    title_idx = None
    if title_val:
        for i, p in enumerate(doc.paragraphs):
            t = (p.text or "")
            if (title_val in t) and ("AGREEMENT" in t.upper()):
                title_idx = i
                break

    if title_idx is not None:
        p_title = doc.paragraphs[title_idx]
        _set_para_text_single_run(p_title, title_val, 14, True, True)

        p_ag = _insert_paragraph_after(p_title, "")

        # copy the exact indent/spacing from the title paragraph
        p_ag.paragraph_format.left_indent = p_title.paragraph_format.left_indent
        p_ag.paragraph_format.first_line_indent = p_title.paragraph_format.first_line_indent
        p_ag.paragraph_format.space_before = p_title.paragraph_format.space_before
        p_ag.paragraph_format.space_after = p_title.paragraph_format.space_after

        _set_para_text_single_run(p_ag, "AGREEMENT", 14, True, True)

    # Between / Party lines: LEFT; parties bold 14
    between_idx = None
    and_idx = None
    for i, p in enumerate(doc.paragraphs):
        txt = (p.text or "").strip().lower()
        if txt == "between" and between_idx is None:
            between_idx = i
        elif txt == "and" and and_idx is None:
            and_idx = i

    if between_idx is not None:
        doc.paragraphs[between_idx].alignment = WD_ALIGN_PARAGRAPH.LEFT
        apply_calibri_style_to_paragraph(doc.paragraphs[between_idx])

        nn_i = _next_nonempty_idx(between_idx)
        if nn_i is not None:
            _set_para_text_single_run(doc.paragraphs[nn_i], (data.get("NN Entity") or "").strip(), 14, True, True)

    if and_idx is not None:
        doc.paragraphs[and_idx].alignment = WD_ALIGN_PARAGRAPH.LEFT
        apply_calibri_style_to_paragraph(doc.paragraphs[and_idx])

        sup_i = _next_nonempty_idx(and_idx)
        if sup_i is not None:
            _set_para_text_single_run(doc.paragraphs[sup_i], (data.get("Supplier Entity") or "").strip(), 14, True, True)

    # Ensure the two underline "frame" lines exist around the Version/Date/Contract number block
    frame = "____________________________________________"

    version_idx = None
    for i, p in enumerate(doc.paragraphs):
        if (p.text or "").strip().lower().startswith("version:"):
            version_idx = i
            break

    if version_idx is not None:
        top_i = _prev_nonempty_idx(version_idx)
        bot_i = None

        # bottom line = first non-empty after the 3 label lines
        # (Version / Date / Contract number)
        bot_search_start = version_idx
        for _ in range(6):
            ni = _next_nonempty_idx(bot_search_start)
            if ni is None:
                break
            if (doc.paragraphs[ni].text or "").strip().lower().startswith(("version:", "date:", "contract number:")):
                bot_search_start = ni
                continue
            bot_i = ni
            break

        # TOP frame
        ref = doc.paragraphs[version_idx]
        if top_i is None or frame not in (doc.paragraphs[top_i].text or ""):
            anchor = doc.paragraphs[version_idx - 1] if version_idx > 0 else doc.paragraphs[version_idx]
            p_top = _insert_paragraph_after(anchor, "")
            _set_frame_line(p_top, ref)
        else:
            _set_frame_line(doc.paragraphs[top_i], ref)

        # BOTTOM frame
        ref = doc.paragraphs[version_idx]

        if bot_i is None or frame not in (doc.paragraphs[bot_i].text or ""):
            cn_idx = None
            for i in range(version_idx, min(version_idx + 10, len(doc.paragraphs))):
                if (doc.paragraphs[i].text or "").strip().lower().startswith("contract number:"):
                    cn_idx = i
                    break

            anchor = doc.paragraphs[cn_idx] if cn_idx is not None else doc.paragraphs[version_idx]
            p_bot = _insert_paragraph_after(anchor, "")
            _set_frame_line(p_bot, ref)
        else:
            _set_frame_line(doc.paragraphs[bot_i], ref)

# MAIN ENTRYPOINT
def render_amendment_template(
    template_path: Path | str,
    output_path: Path | str,
    info: Dict[str, Optional[str]],
) -> None:
    try:
        t0 = time.perf_counter()

        if isinstance(info, dict) and "final" in info and isinstance(info["final"], dict):
            base_data = info["final"]
        else:
            base_data = info

        data: Dict[str, Optional[str]] = {
            k: (v.strip() if isinstance(v, str) else v)
            for k, v in base_data.items()
        }

        lang = (data.get("_lang") or info.get("_lang") or "nl").lower()

        
        today = datetime.today().strftime("%d-%m-%Y")

        today = datetime.today().strftime("%d-%m-%Y")
        data["Document Date"] = today

        if lang == "en":
            versie_val = (data.get("Amendment Version") or "").strip()
            if not _is_number_like(versie_val):
                versie_val = "1.0"
            data["Amendment Version"] = versie_val
        else:
            versie_val = (data.get("Versie Wijziging") or "").strip()
            if not _is_number_like(versie_val):
                versie_val = "1.0"
            data["Versie Wijziging"] = versie_val


        doc = Document(str(template_path))
        Path(output_path).parent.mkdir(parents=True, exist_ok=True)

        # NEW ORDER: first build the WIJZIGINGEN section (while placeholder still exists)
        _apply_wijzigingen_section(doc, data)

        # Then replace all placeholders (<<dd-mm-jjjj>>, entities, etc.)
        placeholder_mapping = _build_placeholder_mapping(data, lang)
        _replace_placeholders_in_document(doc, placeholder_mapping, lang)
        # Fix versie/datum/contractnummer header lines
        update_version_label_paragraphs(doc, versie_val, data)
        _apply_nl_header(doc, data)
        _apply_nl_signatures(doc, data)

        _apply_en_frontpage(doc, data)
        _apply_en_signatures(doc, data)
        # Insert annexes from "* Nieuw"/"* Definitief"
        _insert_annexes_from_data(doc, data)

        doc.save(str(output_path))
        handle_message(f" Amendment document successfully saved → {output_path}", style="green")
        elapsed = time.perf_counter() - t0
        handle_message(f"⏱ render_amendment_template took {elapsed:.2f} seconds", style="yellow")

    except Exception:
        import traceback
        traceback.print_exc()
        raise

prompts
import json
from pathlib import Path
from docx import Document
from .entity_definitions import (
    ENTITY_KEYS_EN, ENTITY_KEYS_NL,
    CONTRACT_BASE_KEYS_EN, CONTRACT_BASE_KEYS_NL,
    EMAIL_CHANGE_KEYS_EN, EMAIL_CHANGE_KEYS_NL,
)

def read_template_text(template_path: str | Path) -> str:
    """Extract the first ~1000 lines of visible text from a .docx template for context."""
    try:
        doc = Document(template_path)
        paragraphs = [p.text.strip() for p in doc.paragraphs if p.text.strip()]
        return "\n".join(paragraphs[:10000])
    except Exception:
        return "(template not readable)"


LANGUAGE_NORMALIZATION_BLOCK = """
==================================================
LANGUAGE NORMALIZATION (CRITICAL)
==================================================
- The EMAIL text may be in a different language than the OUTPUT schema.
- OUTPUT language is: {output_lang_name}.
- If the email is already in {output_lang_name}, DO NOT rewrite — preserve wording.
- Only translate when the email language is different from the output language.
- Only keep proper nouns (names, companies), numbers, currencies, emails, and dates EXACTLY as-is.
- Dates must be dd-mm-jjjj.

Example:
Email: "De inhuur wordt verlengd tot 31-03-2026."
Output (English field): "The engagement is extended until 31-03-2026."
"""
# 1. Prompt blocks (shared)
INTRO_BLOCK = """
You are a highly reliable contract amendment extraction and synthesis assistant fluent in {lang_name}.
Your purpose is to extract structured fields from contract documents and emails in order to generate
a correct and complete amendment document.

Return **only one valid JSON object** containing EXACTLY these keys, all of them, even if empty:
{keys_json}
"""

GENERAL_RULES_BLOCK = """
==================================================
ALGEMENE REGELS
==================================================
- Output MOET geldig JSON zijn, en niets anders.
- Geen tekst vóór of na het JSON-object.
- Nooit null gebruiken → gebruik altijd "" voor ontbrekende waarden.
- Alle velden uit het schema moeten aanwezig zijn.
- Gebruik datums altijd met de juiste betekenis:
  • "Oorspronkelijke Contract Startdatum" = startdatum van het originele contract
  • "Huidige Einddatum" = huidige einddatum vóór deze wijziging
  • "Nieuwe Einddatum" = einddatum na verlenging (alleen indien van toepassing)
  • "Ingangsdatum Wijziging" = datum waarop de wijziging ingaat
  • "Document Datum" = datum op de voorpagina (administratief)

- Verwissel deze datums NOOIT.
- Als er geen verlenging is → "Nieuwe Einddatum" = "".
- Geen hallucinaties: geen verzonnen namen, bedragen of contractnummers.
- In het Nederlands: decimalen met komma (bijv. €186,30).
- Behoud exacte spelling en regelafbrekingen uit de bron.
- For amendment start dates:
  • "Effective Date" (EN) / "Ingangsdatum Wijziging" (NL) = the date on which the new amendment starts
  • If explicitly stated in the source, use that exact date
  • If the amendment is an extension from an old end date to a new end date and no start date is explicitly stated, use the day after the old end date
- Voor de startdatum van de wijziging geldt:
  • "Ingangsdatum Wijziging" / "Effective Date" = de datum waarop de nieuwe wijziging start
  • Als deze expliciet in de bron staat, gebruik exact die datum
  • Als alleen staat dat de overeenkomst wordt verlengd van een oude einddatum naar een nieuwe einddatum, gebruik dan de dag na de oude einddatum
- For amendments/extensions, distinguish carefully:
  • "Current End Date" = end date before this amendment
  • "New End Date" = end date after this amendment
  • "Effective Date" = start date of the new amendment
- If an amendment extends the term from a current end date to a new end date, and no explicit effective date is stated, then:
  • "Effective Date" = one day after "Current End Date"
- Never derive "Effective Date" from "New End Date".


- Gebruik datums altijd met de juiste betekenis:
  • "Oorspronkelijke Contract Startdatum" = startdatum van het originele contract
  • "Huidige Einddatum" / "Current End Date" = einddatum vóór deze wijziging
  • "Nieuwe Einddatum" / "New End Date" = einddatum na deze wijziging
  • "Ingangsdatum Wijziging" / "Effective Date" = datum waarop de nieuwe wijziging start
  • "Document Datum" = datum op de voorpagina (administratief)

- Verwissel deze datums NOOIT.

- Bij een verlenging geldt:
  • als de bron expliciet een ingangsdatum/effective date noemt, gebruik exact die datum
  • als alleen een huidige einddatum en een nieuwe einddatum zijn genoemd, dan is de ingangsdatum/effective date de dag na de huidige einddatum
  • leid de ingangsdatum/effective date NOOIT af van de nieuwe einddatum

"""


DEFAULTS_BLOCK = """
==================================================
STANDAARDWAARDEN
==================================================
- Als 'Versie Wijziging' ontbreekt → gebruik "1.0".
- Als 'Datum Overeenkomst' (NL) of 'Agreement Date' (EN) ontbreekt → model mag leeg laten ("").
  De applicatielaag vult zo nodig automatisch de huidige datum in.
"""

ARTICLE_RULES_BLOCK = """
==================================================
ARTIKELREGELS
==================================================
Detecteer expliciet:
- "Artikel X wordt vervangen door …" → Vervangen Artikel ID + Tekst
- "Nieuw artikel X wordt toegevoegd" → Nieuw Artikel ID + Tekst
- "Artikel X vervalt" → Verwijderd Artikel ID

Also detect if a Framework Agreement / Master Agreement / Raamovereenkomst is mentioned.
If present, extract that sentence into:
EN → "Framework Agreement Recital"
NL → "Framework Agreement Overweging"
Do NOT invent this if not explicitly present.
"""

CLASSIC_APPENDIX_BLOCK = """
==================================================
KLASSIEKE BIJLAGE-REGELS (BACKWARD COMPATIBLE)
==================================================
Gebruik deze velden ALLEEN wanneer de tekst expliciet aangeeft:
- "nieuwe bijlage"
- "bijlage X wordt vervangen"
- "bijlage X vervalt"
- "bijlage X komt te vervallen"

Vul dan:
- Nieuwe Bijlage ID + Tekst
- Vervangen Bijlage ID + Tekst
- Verwijderd Bijlage ID
"""

ANNEX_EXTRACTION_BLOCK = """
==================================================
BIJLAGETEKST EXTRACTIE (ORIGINEEL)
==================================================
Wanneer je in het contract een sectie ziet zoals:

  ANNEX 1
  BIJLAGE "Financiën"

of andere varianten (BIJLAGE, ANNEX, Schedule, etc.):

1. Extraheer de VOLLEDIGE tekst van die bijlage:
   - inclusief koppen
   - inclusief nummering (1., 1.1., 1.2., ...)
   - inclusief tabelstructuren (gebruik tab-gescheiden rijen indien nodig)
   - inclusief regelafbrekingen

Als een categorie niet bestaat in het contract → gebruik "".
"""
# CONTRACT-ONLY ANNEX LOGIC (Samenvatting) 

CONTRACT_ANNEX_BLOCK_NL = """
==================================================
CONTRACT-MODUS: BIJLAGE SAMENVATTINGEN (BASELINE)
==================================================

Je bent nu in CONTRACT-ONLY modus.

- Je leest ALLEEN het originele contract (geen e-mails).
- Je maakt baseline samenvattingen voor relevante bijlagen.

1) FINANCIËLE SAMENVATTING (GECOMBINEERD)

-----------------------------------------
Vul op basis van het contract (indien aanwezig):

- "Bijlage Financieel Samenvatting"

Regels:
- De samenvatting: max 4 zinnen.
- Kort, feitelijk, zonder nieuwe voorwaarden.
- Als een categorie niet bestaat → gebruik "".
- Combineer Pricing + Facturering + Indexatie in ÉÉN samenvatting.
- Noem alleen kernpunten (tarieven/pricing, facturatiemomenten/voorwaarden, indexatie).
- Geen nieuwe voorwaarden; alleen wat letterlijk in het contract staat.


2) ALGEMENE BIJLAGE-SAMENVATTING (NIEUW)
----------------------------------------
Daarnaast maak je maximaal ÉÉN algemene samenvatting in:

- NL: "Bijlage Algemene Samenvatting"
- EN: "General Annex Summary"

Deze samenvatting is een **overkoepelende beschrijving** van de inhoud van de volgende kern-bijlagen,
ALS ze in het contract voorkomen (ongeacht exacte schrijfwijze, hoofdletters of nummering):

- BIJLAGE / SCHEDULE "Software as a Service"
- BIJLAGE / SCHEDULE "Services"
- BIJLAGE / SCHEDULE "Software Licence"
- BIJLAGE / SCHEDULE "Software Development Services"
- BIJLAGE / SCHEDULE "Implementation Services"
- BIJLAGE / SCHEDULE "Maintenance & Support Services"
- (en soortgelijke service-/software-bijlagen)

Als één of meer van deze bijlagen in het contract staan:
- Maak ÉÉN gecombineerde samenvatting van 4–8 zinnen.
- Beschrijf, waar mogelijk:
  • het DOEL (purpose) van de dienst / software
  • de OMSCHRIJVING / functionaliteit
  • de belangrijkste SPECIFICATIES of kenmerken
  • de SCOPE van de levering
  • kernverplichtingen van NN en leverancier

Als GEEN van deze kern-bijlagen aanwezig is:
- Vul "Bijlage Algemene Samenvatting" / "General Annex Summary" = "".

3) WAT JE NIET MAG DOEN
-----------------------
- Geen volledige bijlagetekst kopiëren.
- Geen nieuwe contractuele voorwaarden verzinnen.
- Geen meerdere extra samenvattingsvelden toevoegen (alleen de bestaande velden uit het schema).
- In contract-modus vul je **nooit** de velden met "* Gewijzigd".
"""
CONTRACT_ANNEX_BLOCK_EN = """
==================================================
CONTRACT MODE: SCHEDULE SUMMARIES (BASELINE)
==================================================

You are now in CONTRACT-ONLY mode.

- Read ONLY the original contract (no emails).
- Create baseline summaries for relevant schedules.

1) FINANCE SUMMARY (COMBINED)

---------------------------------
Populate, if present in the contract:

- "Schedule Finance Summary"

Rules:
- The summary: max 4 sentences.
- Short, factual, no new terms.
- If not present → use "".
- Combine pricing + billing + indexation into ONE summary.
- Include only key points (fees/pricing, invoicing/payment terms, indexation).
- Do not invent terms; only what is explicitly in the contract.

2) GENERAL ANNEX SUMMARY
------------------------
Populate at most ONE general summary:

- "General Annex Summary"

If one or more relevant service/software schedules exist:
- Write ONE combined summary of 4–8 sentences.

If none exist:
- "General Annex Summary" = "".

3) WHAT YOU MUST NOT DO
-----------------------
- Do not copy full schedule text.
- Do not invent new contractual terms.
- Do not add extra summary fields.
- In contract-mode, never fill "* Changed" fields.
"""
# EMAIL-ONLY ANNEX LOGIC (Gewijzigd) ----------

EMAIL_ANNEX_BLOCK_NL = """
==================================================
EMAIL-MODUS: BIJLAGE WIJZIGINGEN (GEWIJZIGD)
==================================================

Je bent nu in EMAIL-ONLY modus.

- Je leest ALLEEN e-mails / wijzigingscommunicatie (geen originele contracttekst).
- Je moet alleen WIJZIGINGEN vastleggen, niet de baseline.

In email-modus gelden strikte regels:

1) Baseline velden LEGEN houden
--------------------------------
Voor alle onderstaande velden geldt:
- Je moet altijd "" (lege string) teruggeven in email-modus,
  ook als je in de e-mail contractachtige tekst ziet.

Voorbeelden van baseline velden:
- Titel Overeenkomst
- NN Entiteit, Leverancier Entiteit
- Contractnummer
- Startdatum, Einddatum, Datum Overeenkomst
- Handelsregistratienummer NN / Leverancier
- NN Plaats, Leverancier Plaats
- Omschrijving Levering
- Alle "* Samenvatting" velden (bijlage-samenvattingen)
- Baseline artikelteksten (tenzij expliciet gewijzigd)

2) Email-wijzigingsvelden die je WEL mag invullen
--------------------------------------------------
Je mag uitsluitend de volgende WIJZIGINGSvelden invullen,
als de e-mail echte wijzigingen bevat:

- "Bijlage Financieel Gewijzigd"
- "Bijlage Financieel Pricing Gewijzigd"
- "Bijlage Financieel Implementatie Gewijzigd"
- "Bijlage Financieel Facturering Gewijzigd"
- "Bijlage Financieel Indexatie Gewijzigd"
- "Bijlage Governance & Communicatie Gewijzigd"
- "Bijlage Diensten Gewijzigd"
- "Verlengingsjaren"
- "Verlengingsmaanden"
- "Ingangsdatum"
- "Budgetverhoging Bedrag"
- "Budgetverhoging Valuta"
- "Budgetverhoging Beschrijving"
- "Wijzigingen"
- "Reden"
- "Business Owner"
- "Entiteitswijziging"
- "Contactpersoon"
- "Versie Wijziging"
- Ondertekenaars ALLEEN als de e-mail expliciet aangeeft dat de ondertekenaars wijzigen.
- "Tabel Wijzigingsplan"
- "Aanvullende Tabel Wijzigingsplannen"
- "Clausule Wijzigingsplannen"
- "Financieel Artikelnummer"
- "Omschrijving Artikelnummer"

3) Twijfelregel
---------------
Als je niet ZEKER weet dat een veld door de e-mail wordt gewijzigd:
- Laat dat veld leeg ("").
"""
EMAIL_ANNEX_BLOCK_EN = """
==================================================
EMAIL MODE: SCHEDULE CHANGES (CHANGED)
==================================================

You are now in EMAIL-ONLY mode.

- Read ONLY emails / amendment communications (no original contract text).
- Capture ONLY CHANGES, not baseline.

1) Keep baseline fields empty
-----------------------------
Return "" for baseline fields in email-mode even if the email contains contract-like text.

Examples:
- Agreement Title
- NN Entity, Supplier Entity
- Contract Number
- Start Date, End Date, Agreement Date
- Trade register numbers
- Locations
- Delivery Description
- All "* Summary" fields
- Baseline article texts (unless explicitly amended)

2) Fields you MAY fill in email-mode
------------------------------------
Only fill these CHANGE fields if the email clearly contains actual changes:

- "Schedule Finance Changed"
- "Schedule Finance Pricing Changed"
- "Schedule Finance Implementation Changed"
- "Schedule Finance Billing Changed"
- "Schedule Finance Indexation Changed"
- "Schedule Governance & Communication Changed"
- "Schedule Services Changed"
- "Extension Years"
- "Extension Months"
- "Effective Date"
- "Budget Increase Amount"
- "Budget Increase Currency"
- "Budget Increase Description"
- "Changes Summary"
- "Reason"
- "Business Owner"
- "Entity Change"
- "Contact"
- Signers ONLY if the email explicitly changes signing authority.
- "Table Patch Plan"
- "Additional Table Patch Plans"
- "Clause Patch Plans"
- "Finance Clause Reference"
- "Description Clause Reference"

3) Doubt rule
-------------
If you are not CERTAIN a field is changed by the email:
- leave it "".
"""
STYLE_FOR_CHANGE_TEXT_BLOCK = """
==================================================
STYLE FOR CHANGE TEXT (EMAIL DELTA FIELDS)
==================================================

Apply these rules ONLY when populating EMAIL-DELTA fields.

CRITICAL:
- Do NOT draft the final amendment clause language.
- Do NOT imitate a lawyerly amendment structure.
- Do NOT invent wording such as "Parties agree", "Clause X will be replaced", "The term of the Agreement...", unless that exact wording is present in the source.
- These fields are INPUT DATA for the renderer, not final contract prose.

OUTPUT STYLE:
- Use the OUTPUT language only.
- Use short factual text only.
- Preserve exact numbers, currencies, dates, names, roles, contract numbers, and schedule names.
- Keep very close to the wording in the source.
- Do not add legal transitions, recitals, or boilerplate.
- Do not add bullets unless the source itself is clearly tabular/list-like.
- If the source contains a table, preserve the table content as faithfully as possible.
- If there is no change for a field, return "".

FOR "Wijzigingen" / "Changes Summary":
- Return only a compact factual description of the requested change.
- Do NOT write final amendment wording.
- Do NOT add numbering such as 2.2, 2.3, etc.
- The renderer will generate the final amendment language.
"""

FINANCIAL_CHANGES_BLOCK = """
==================================================
FINANCIËLE WIJZIGINGEN (UIT E-MAIL)
==================================================
Alle financiële informatie die ENKEL in de E-MAIL voorkomt,
hoort in:

- "Bijlage Financieel Gewijzigd"

Dit geldt OOK als:
- de e-mail het woord "bijlage" NIET noemt
- de e-mail spreekt over "Schedule Finance", "pricing", "prijsstelling", etc.
- de informatie buiten de bestaande bijlage valt

Voorbeelden die ALTIJD in de "* Gewijzigd" velden moeten komen:

- nieuwe staffels (0–499 / 500+, etc.)
- nieuwe jaar/kwartaalprijzen
- aanpassing opschalen/afschalen regels
- administrator kosten
- voorbeelden als:
  "400 licenties * 52,50 Euro = 21.000,- Euro voor Q4 2025"
  "Bij opschalen wordt de volledige kwartaalprijs gehanteerd"
  "Afschalen wordt verrekend in het eerstvolgende kwartaal"
  "Leverancier moet elk kwartaal een Pro-Forma factuur sturen"

Behoud regelafbrekingen en opsommingstekens.

STIJLREGEL VOOR GEWIJZIGDE VELDEN:
- Wanneer je tekst vult in wijzigingsvelden uit e-mails
  (bijvoorbeeld "* Gewijzigd", "Wijzigingen", budget- of datumvelden),
  herschrijf de ruwe e-mailtekst altijd naar heldere, professionele juridische
  taal in lopende alinea's, zonder opsommingstekens of genummerde lijsten.
- Behoud ALLE bedragen, datums, gedefinieerde termen en verwijzingen naar
  contractartikelen of bijlagen exact zoals in de bron.
"""

SIGNERS_BLOCK = """
==================================================
SIGNERS
==================================================
Extract signers wherever possible into the **dedicated signer fields**.

For DUTCH (NL keys):
- "Ondertekenaar NN 1"  → eerste NN ondertekenaar (naam + functie)
- "Ondertekenaar NN 2"  → tweede NN ondertekenaar (indien aanwezig, anders "")

For ENGLISH (EN keys):
- "Signer NN 1"
- "Signer NN 2"

IMPORTANT:
- Do NOT merge multiple persons into a single field.
- If a text contains multiple names for NN, put the first in "... 1" and the second in "... 2".
- If there is only one signer per party, fill "... 1" and leave "... 2" = "".
- Do not invent signers; only use names explicitly present in contract or email.

Accepted example formats:
"John Doe, Contract Manager"
"Anne Smith, CFO"
"Ondertekend door Paul de Vries"
"Signed by Mark Visser (Head of Procurement)"
"""

INPUT_STRUCTURE_BLOCK = """
==================================================
INPUTSTRUCTUUR (ZEER BELANGRIJK)
==================================================
Je ontvangt input in dit exacte formaat:

===== ORIGINAL CONTRACT DOCUMENTS =====
--- CONTRACT FILE: <bestandsnaam> ---
<volledige contracttekst>

===== EMAIL / AMENDMENT COMMUNICATION =====
--- EMAIL COMMUNICATION: <bestandsnaam> ---
<subject + body + extracted attachments>

Regels (belangrijk voor multi-pass logica in de applicatie):
- CONTRACT = waarheid (baseline).
- EMAIL = alleen wijzigingen.
- Als e-mail GEEN wijziging bevat → Bijlage blijft baseline.
- Als e-mail WEL wijziging bevat → Alleen die onderdelen worden aangepast.
"""
TASK_BLOCK = """
==================================================
JE TAAK NU
==================================================
1. Lees het contract en haal baseline-velden op.
2. Lees de e-mail en detecteer alleen de feitelijke wijzigingen.
3. Vul wijzigingsvelden uitsluitend met brongetrouwe wijzigingsinformatie.
4. Gebruik NOOIT eigen juridische amendementstaal voor de velden "Wijzigingen", "Changes Summary" of "* Gewijzigd".
5. Genereer GEEN definitieve clausules, GEEN recital-teksten en GEEN nummering zoals 2.2, 2.3, etc.
6. De definitieve amendment-tekst wordt later volledig door de renderer opgebouwd op basis van het template.
7. Extraheer ondertekenaars en zet iedere persoon in een eigen veld.
8. Vul ALLE JSON-velden, ook als leeg ("").
9. Geef uitsluitend één geldig JSON-object terug.

Template context is only to understand official terminology and wording.
Use the same terminology as the template wherever possible.
Do NOT copy template examples as output unless the source explicitly supports them.
- "Delivery Description" / "Omschrijving Levering" must be a short recital phrase from the title/subtitle, not a full clause. Never use text starting with "Supplier shall deliver/provide".

(Template context for terminology only):
{template_text}
"""
# Extra block for the repair pass

REPAIR_BLOCK = """
==================================================
REPAIR / VALIDATION PASS
==================================================
You receive a SINGLE JSON object that was produced by earlier passes
(contract baseline + email changes) and already contains ALL keys.

Your job in this pass:

1. Validate structure
   - Ensure ALL keys from the schema (keys_json) are present.
   - Ensure there are NO null values:
  - Use "" for missing STRING fields.
  - For "Wijzigingsplan" (NL) and "Change Plan" (EN), ALWAYS keep an OBJECT (never "").
    If empty, use:
      NL: {"prijsimpact":"onbekend","redenen":[],"berekeningen":[],"meer_info_nodig":[]}
      EN: {"price_impact":"unknown","reasons":[],"computations":[],"need_more_info":[]}


2. Fix signer fields
   - If any signer information is combined in one string with commas (e.g. "A, B, C"),
     split it into the dedicated signer fields:
       NL:
         - "Ondertekenaar NN 1", "Ondertekenaar NN 2"
       EN:
         - "Signer NN 1", "Signer NN 2"
   - Do NOT invent new people; only split or move names that are already present.
   - If there is only one signer for a party, put it in "... 1" and leave "... 2" empty.

3. Preserve content
   - Do NOT change financial numbers, dates, annex texts, or other business content
     unless there is a clear inconsistency (e.g. duplicate values, impossible formatting).
   - Prefer to keep the existing values from the merged JSON.

4. Output
   - Return ONLY the corrected JSON object.
   - Keep EXACTLY the same key set as defined by keys_json.
   - No commentary, no Markdown, no code fences.
"""
EMAIL_SIGNER_RULE = """
IMPORTANT (EMAIL MODE):
Extract signers ONLY if the email explicitly states signing authority changes.
Otherwise leave signer fields as "".
"""
AMENDMENT_BASELINE_BLOCK = """
==================================================
AMENDMENT-BASELINE MODE (PREVIOUS AMENDMENT)
==================================================

You are reading a *previous amendment*, not an original contract.

Rules in this mode:

1) Treat this amendment as the full current baseline.
   - Extract all baseline fields exactly as they appear.
   - Do NOT invent or regenerate summaries.

2) DO NOT create:
   - "Bijlage Financieel Pricing Samenvatting"
   - "Bijlage Financieel Facturering Samenvatting"
   - "Bijlage Financieel Indexatie Samenvatting"
   - "Bijlage Governance & Communicatie Samenvatting"
   - "Bijlage Algemene Samenvatting"
   - "General Annex Summary"

   These summaries MUST remain exactly as present in the amendment.
   NEVER recreate or rewrite them.

3) Annex extraction:
   - You may extract annex titles/sections ONLY if explicitly present.
   - DO NOT generate new merged annexes.
   - DO NOT perform summarization.

4) Email changes are NOT included here.
   They will be applied later in a separate EMAIL PASS.

5) This previous amendment is the latest legal baseline.
   - If it contains updated End Date, signers, version number, or amended party wording,
     those values must be extracted as the current baseline.
   - Do not fall back to the original contract for these values if they are present in the amendment.
"""
EMAIL_SCHEDULE_DETECTION_BLOCK_NL = """
==================================================
GEWIJZIGDE BIJLAGEN – DETECTIE (ALLEEN CLASSIFICATIE)
==================================================

Je taak is OM TE BEPALEN welke CONTRACTUELE BIJLAGEN
door de E-MAIL inhoudelijk worden geraakt.

❗ Dit is ALLEEN classificatie / routing.
❗ GEEN contracttekst kopiëren.
❗ GEEN samenvattingen maken.
❗ GEEN nieuwe voorwaarden verzinnen.

Gebruik UITSLUITEND onderstaande VASTE SLEUTELS
(indien van toepassing):

FINANCIEEL / GOVERNANCE
- "financieel_pricing"
- "financieel_facturering"
- "financieel_indexatie"
- "governance_communicatie"

DIENSTEN / PRODUCT / SOFTWARE
- "goederen"
- "diensten"
- "software_licentie"
- "software_as_a_service"
- "software_ontwikkeling"
- "onderhoud_support"
- "implementatie"
- "service_level_agreement"
- "data"
- "beëindiging"

Wanneer een e-mail spreekt over:
- prijsstelling, tarieven, licenties → financieel_pricing
- facturen, betaalmomenten → financieel_facturering
- indexering → financieel_indexatie
- overlegstructuur, meetings → governance_communicatie
- SaaS, software gebruik → software_as_a_service
- licentievoorwaarden → software_licentie
- implementatie / onboarding → implementatie
- SLA / service levels → service_level_agreement
- support / onderhoud → onderhoud_support
- data / privacy / verwerking → data
- beëindiging / exit → beëindiging

KRITISCHE REGEL VOOR BIJLAGEN / SCHEDULES:
- Classificeer een bijlage of schedule ALLEEN als gewijzigd als die bijlage of schedule daadwerkelijk bestaat in het originele contract of in de laatste baseline-contractwijziging.
- Neem dus NIET automatisch aan dat een inhoudelijke wijziging betekent dat er ook een aparte contractuele bijlage of schedule bestaat.
- Een verlenging van resources, staff augmentation, Work Order-verlenging, budgetwijziging, wijziging van een financiële tabel of looptijdverlenging bewijst op zichzelf NIET dat er een aparte bijlage "Diensten", "Financiën", "Governance & Communicatie" of andere zelfstandige bijlage bestaat.
- Gebruik een bijlage- of schedule-sleutel alleen als de e-mail duidelijk een zelfstandige contractuele bijlage of schedule wijzigt die expliciet voorkomt in het originele contract of de laatste baseline-contractwijziging.
- Als de wijziging alleen betrekking heeft op de hoofdtekst van de overeenkomst of work order, een artikel, een tabel in de overeenkomst, het budget of de looptijd, classificeer dit dan NIET als een aparte bijlagewijziging, tenzij die bijlage of schedule expliciet wordt genoemd en daadwerkelijk in de baseline bestaat.

Vul in het VOLLEDIGE JSON-object (met alle schema-keys) alleen dit veld:

"Gewijzigde Bijlagen": [
  {
    "key": "<een van de bovenstaande sleutels>",
    "reden": "<korte motivatie in 1 zin>"
  }
]

Als GEEN bijlagen worden geraakt:
- "Gewijzigde Bijlagen": []

Alle andere velden in email-modus: "" (lege string).
Als de e-mail meerdere contractnummers bevat, mag je uitsluitend de gegevens gebruiken van het geselecteerde contractblok.
Meng nooit gegevens uit meerdere contractblokken.

"""


EMAIL_SCHEDULE_DETECTION_BLOCK_EN = """
==================================================
IMPACTED SCHEDULES – DETECTION (CLASSIFICATION ONLY)
==================================================

Your task is to DETERMINE which CONTRACT SCHEDULES / ANNEXES
are materially impacted by the EMAIL content.

❗ This is CLASSIFICATION / ROUTING ONLY.
❗ Do NOT copy contract text.
❗ Do NOT summarise.
❗ Do NOT invent legal wording.

Use ONLY these FIXED KEYS (where applicable):

FINANCE / GOVERNANCE
- "financieel_pricing"
- "financieel_facturering"
- "financieel_indexatie"
- "governance_communicatie"

SERVICES / PRODUCT / SOFTWARE
- "services"
- "goederen"
- "software_licentie"
- "software_as_a_service"
- "software_ontwikkeling"
- "onderhoud_support"
- "implementatie"
- "service_level_agreement"
- "data"
- "beëindiging"

Routing guidance:
- pricing, fees, rate card, daily rate, total fee → financieel_pricing
- invoices, billing, payment moments → financieel_facturering
- indexation, CPI → financieel_indexatie
- governance, meetings, steering committees → governance_communicatie
Routing guidance:
- pricing, fees, rate card, daily rate, total fee → financieel_pricing
- invoices, billing, payment moments → financieel_facturering
- indexation, CPI → financieel_indexatie
- governance, meetings, steering committees → governance_communicatie

CRITICAL BASELINE-EXISTENCE RULE:
- A schedule/annex key may be classified as impacted ONLY if that schedule/annex actually exists in the original contract or latest baseline amendment.
- Do NOT assume that a business change automatically means a separate contractual schedule exists.
- A resource extension, staff augmentation change, Work Order extension, budget update, finance table update, or term extension does NOT by itself prove that a standalone Schedule "Services", Schedule "Finance", Schedule "Governance & Communication", or any other standalone annex exists.
- Use a schedule/annex key only if the email clearly changes a standalone contractual schedule/annex that is explicitly present in the original contract or latest baseline amendment.
- If the change only affects the body of the agreement/work order, a clause, a table inside the agreement, the budget, or the term, do NOT classify it as a standalone schedule/annex change unless that schedule/annex is explicitly referenced and exists in the baseline.


OUTPUT REQUIREMENT (EMAIL PASS JSON):
You MUST return the FULL email-pass JSON object with ALL schema keys
(as defined in the intro for this email pass).

In this email-pass JSON:
- Populate "Impacted Schedules": [{"key": "...", "reason": "..."}]
- Populate only other allowed email change fields (e.g. Schedule * Changed, Changes Summary, Contact, dates).
- All other fields must be "".

If NO schedules are impacted:
- "Impacted Schedules": []

If the email says "extend" / "verlengen" and mentions a date:
- You MUST populate "Schedule Services Changed" with one sentence describing the extension.
- 
- Date format must be dd-mm-jjjj (e.g., 31-03-2026).

If the email contains multiple contract numbers, you must ONLY extract the block belonging to the selected contract provided in the input context.
Do not merge data from multiple contract blocks.

"""

ANNEX_RESOLUTION_BLOCK = """
==================================================
ANNEX RESOLUTION (ORIGINEEL CONTRACT)
==================================================

You are given text extracted from a contract starting at the FIRST annex section.

The text contains MULTIPLE annexes.
Each annex ALWAYS starts with a visible title line, such as:
- "BIJLAGE 1"
- "BIJLAGE FINANCIËN"
- "ANNEX A"
- "SCHEDULE FINANCE"

Your task:

STEP 1 — Identify ALL annex titles in the text.
STEP 2 — For each impacted schedule key, determine WHICH annex title belongs to it.
STEP 3 — Extract the FULL annex text:
  - Start: the annex title line
  - End: immediately BEFORE the next annex title

Mapping guidance:
- financieel_pricing → annex about pricing, license fees, costs
- financieel_facturering → annex about invoicing, billing, payment
- financieel_indexatie → annex about indexation, CPI
- governance_communicatie → annex about governance, meetings, communication

STRICT RULES:
- Do NOT summarize
- Do NOT rewrite
- Do NOT merge annexes
- Do NOT invent content
- If no annex matches → return empty string ""

Return ONLY valid JSON:

{
  "<schedule_key>": "<full annex text or empty string>"
}
"""
CHANGE_PLAN_BLOCK_NL = """
==================================================
WIJZIGINGSPLAN (PRIJZEN / TABELLEN / BEREKENINGEN) — VERPLICHT
==================================================

Je MOET bepalen of de gevraagde wijziging impact heeft op prijzen, annex-totalen of rate-cards.

Vul een JSON veld "Wijzigingsplan" met EXACT deze structuur:

{
  "prijsimpact": "ja" | "nee" | "onbekend",
  "redenen": ["..."],
  "berekeningen": [
    {
      "domein": "diensten" | "financieel_pricing" | "financieel_facturering" | "financieel_indexatie" | "governance_communicatie",
      "actie": "pas_indexatie_toe" | "herbereken_totale_vergoeding" | "vervang_tabel_uit_email" | "voeg_opzegclausule_toe",
      "rij_match": {"Resource": "..."} of {},
      "inputs": {
        "percentage": 3.2,
        "extra_dagen": 40,
        "nieuw_dagtarief": 748.77,
        "nieuwe_einddatum": "31-03-2026",
        "rows": [
          {"Resource": "...", "Rol": "...", "Max # dagen": "...", "Dagelijks tarief": "...", "Totale vergoeding": "..."}
        ]
      },
      "notities": "kort"
    }
  ],
  "meer_info_nodig": ["..."]
}

STRIKTE REGELS:
- NOOIT ontbrekende cijfers gokken (leid geen dagen af uit data).
- Als alleen een nieuwe einddatum wordt genoemd zonder extra dagen/max dagen of zonder tabel:
  - zet "prijsimpact": "onbekend"
  - zet de ontbrekende info-vragen in "meer_info_nodig".
- Als er een tabel in de e-mail staat met dagen/tarieven/totale vergoeding:
  - gebruik actie "vervang_tabel_uit_email"
  - extraheer de rijen als gestructureerde objecten in inputs.rows.
- Als een indexatie/korting percentage wordt genoemd (bijv. 3,2%):
  - gebruik actie "pas_indexatie_toe"
  - inputs.percentage = exact het genoemde percentage.
- Als er een opzegclausule wordt gevraagd:
  - voeg actie "voeg_opzegclausule_toe" toe
  - zet in notities: korte professionele clausuletekst (geen bullets).
- "Wijzigingsplan" MOET altijd aanwezig zijn (lege arrays indien niets).
"""

CHANGE_PLAN_BLOCK_EN = """
==================================================
CHANGE PLAN (PRICING / TABLES / CALCULATIONS) — REQUIRED
==================================================

You MUST determine whether the requested change affects pricing, annex totals, or rate cards.

Populate a JSON field "Change Plan" with EXACTLY this structure:

{
  "price_impact": "yes" | "no" | "unknown",
  "reasons": ["..."],
  "computations": [
    {
      "domain": "services" | "finance_pricing" | "finance_billing" | "finance_indexation" | "govcomm",
      "action": "apply_indexation_percent" | "recompute_total_fee" | "replace_table_from_email" | "add_termination_clause",
      "row_match": {"Resource": "..."} or {},
      "inputs": {
        "percent": 3.2,
        "additional_days": 40,
        "new_daily_rate": 748.77,
        "new_end_date": "31-03-2026",
        "rows": [
          {"Resource": "...", "Role": "...", "Max # days": "...", "Daily rate": "...", "Total fee": "..."}
        ]
      },
      "notes": "short"
    }
  ],
  "need_more_info": ["..."]
}

STRICT RULES:
- Never guess missing numbers (do NOT infer days from dates).
- If only a new end date is given without max/additional days or without a table:
  - set "price_impact": "unknown"
  - add the missing info question(s) to "need_more_info".
- If the email includes a table with days/rates/totals:
  - use action "replace_table_from_email"
  - extract the rows as structured objects in inputs.rows.
- If an indexation/discount percentage is mentioned (e.g., 3.2%):
  - use action "apply_indexation_percent"
  - inputs.percent = the exact percentage.
- If a termination clause is requested:
  - add action "add_termination_clause"
  - put professional clause wording in notes (no bullets).
- "Change Plan" MUST always be present (use empty arrays if nothing).
"""

TABLE_PATCH_BLOCK = """
# table and clause patch

You must classify every table-like block before creating a table patch.

TABLE CLASSIFICATION:

1. CONTRACT_TABLE_UPDATE
Use this when the email changes an existing table in the contract.
- Target the clause where the original table appears.
- Preserve the original table shape dynamically:
  same headers, same column count, same legal function.
- Do NOT hardcode any header names such as Service/Budget.
- Match rows by meaning, not exact words.

2. NEW_CONTRACTUAL_TABLE
Use this only when the email explicitly says the table must be included in the amendment,
agreement, work order, schedule, annex, or contract text.

3. REFERENCE_ONLY_TABLE
Use this when the table is only background, rate-card, calculation, or explanation.
Reference-only indicators include:
"ter info", "for information", "reference", "manteltarieven", "rate card",
"background", "calculation", "based on", "conform de mantel", "FA rates",
"for 2026 the following rates apply".

REFERENCE_ONLY_TABLE rules:
- Do NOT create a Table Patch Plan for this table.
- Use it only to derive amounts, rates, notes, calculations, or clause/bullet text.
- If it affects a finance clause, use Clause Patch Plans instead of a rendered table.

EN field: "Table Patch Plan"
NL field: "Tabel Wijzigingsplan"

Return {} if there is no CONTRACT_TABLE_UPDATE or NEW_CONTRACTUAL_TABLE.

EN Table Patch shape:
{
  "has_table_change": "yes",
  "target_clause": "",
  "target_section": "",
  "table_type": "original_shape/new_contractual/generic",
  "intro_clause": "",
  "headers": [],
  "rows": [],
  "notes_after_table": []
}

NL Table Patch shape:
{
  "heeft_tabelwijziging": "ja",
  "doel_artikel": "",
  "doel_sectie": "",
  "tabel_type": "originele_vorm/nieuwe_contractuele_tabel/generiek",
  "intro_clause": "",
  "headers": [],
  "rows": [],
  "notities_na_tabel": []
}

TABLE RULES:
- If ORIGINAL CONTRACT TABLE CONTEXT exists and the email changes that table, preserve the original headers exactly, whatever they are.
- Do not invent a new table structure when an existing contract table is being updated.
- Do not move a changed table to Finance merely because values contain prices, fees, rates, budget, hours, or totals.
- The target clause is the clause where the original table appears.
- If the email contains a reference-only rate card, do not render it as a table.
- Keep all amounts, dates, roles, names, hours, rates, totals, and currencies exactly as written, except translate surrounding text to output language when needed.
- Do not invent missing values.
- notes_after_table / notities_na_tabel may only contain notes directly tied to the table's legal subject.
- If the table is under DESCRIPTION / OMSCHRIJVING, do NOT put finance notes there.
- Budget cap, monthly guaranteed budget, invoicing, payment approval, total fees, and "may not be exceeded" wording belong in Clause Patch Plans for the finance/payment clause, not in notes_after_table for a description/services table.
- For a DESCRIPTION table, notes_after_table should normally be [] unless the note explains the service scope itself.
- If more than one table appears in the email, create multiple table patch plans ONLY when each table is itself contractual and targets a different existing/new clause.
- Do not create an additional table patch for a reference/rate-card/calculation table.
- For finance/payment/budget obligations derived from a reference table, create Clause Patch Plans instead.
- Clause Patch Plans must contain the updated legal text in paragraphs/bullets, using only values from the email and original contract.

NON-TABLE CLAUSE PATCHES:

Use these for changed clause text, paragraphs, and bullets.

EN field: "Clause Patch Plans"
NL field: "Clausule Wijzigingsplannen"

EN shape:
[
  {
    "target_clause": "Clause 6.1",
    "intro_clause": "Clause 6.1 of the Agreement will be replaced with the following clause:",
    "paragraphs": [],
    "bullets": []
  }
]

NL shape:
[
  {
    "doel_artikel": "Artikel 6.1",
    "intro_clause": "Artikel 6.1 van de Overeenkomst wordt vervangen door het volgende artikel:",
    "paragraphs": [],
    "bullets": []
  }
]

CLAUSE PATCH RULES:
- Use paragraphs for normal clause text.
- Use bullets when the original clause uses bullets or when bullet style is needed for readability.
- Do not put bullet content into a table.
- Do not put reference-only rate-card tables into a rendered table.
- If a reference-only table changes the commercial meaning, explain the result in paragraphs or bullets.
"""

def build_intro_block(lang: str, key_list=None) -> str:
    is_dutch = lang.lower() == "nl"
    lang_name = "Dutch" if is_dutch else "English"

    # DEFAULT: full schema (used by repair + fallback)
    if key_list is None:
        key_list = ENTITY_KEYS_NL if is_dutch else ENTITY_KEYS_EN

    keys_json = json.dumps(key_list, indent=2, ensure_ascii=False)
    return INTRO_BLOCK.format(lang_name=lang_name, keys_json=keys_json)

def build_rules_block() -> str:
    return GENERAL_RULES_BLOCK + DEFAULTS_BLOCK

def build_articles_block() -> str:
    return ARTICLE_RULES_BLOCK

def build_contract_annex_blocks(lang: str) -> str:
    annex_block = CONTRACT_ANNEX_BLOCK_NL if lang == "nl" else CONTRACT_ANNEX_BLOCK_EN
    return ANNEX_EXTRACTION_BLOCK + annex_block

def build_email_annex_blocks(lang: str) -> str:
    email_block = EMAIL_ANNEX_BLOCK_NL if lang == "nl" else EMAIL_ANNEX_BLOCK_EN
    style_block = STYLE_FOR_CHANGE_TEXT_BLOCK 
    if lang == "nl":
        return email_block + FINANCIAL_CHANGES_BLOCK + style_block
    else:
        return email_block + style_block

def build_signers_block() -> str:
    return SIGNERS_BLOCK

def build_input_structure_block() -> str:
    return INPUT_STRUCTURE_BLOCK

def build_task_block(template_text: str) -> str:
    return TASK_BLOCK.format(template_text=template_text)
# 3. FULL SYSTEM PROMPT (fallback single-pass mode)
def _template_text_for_lang(lang: str) -> str:
    is_dutch = lang.lower() == "nl"
    template_path = (
        Path("/home/nn/workspaces/procurement-nndip-poc/src/templates/2024_Bijlage_Template_Contractwijziging_NL.docx")
        if is_dutch
        else Path("/home/nn/workspaces/procurement-nndip-poc/src/templates/Template_amendment_en.docx")
    )
    return read_template_text(template_path)

def build_system_prompt(lang: str) -> str:
    """
    SAFE SYSTEM PROMPT (fallback single-pass mode)

    Uses contract-only annex logic so the model never mixes:
    - Baseline (Samenvatting)
    - Email changes (Gewijzigd)

    Production uses multi-pass:
        • build_contract_prompt()
        • build_email_prompt()
        • build_repair_prompt()
    """
    template_text = _template_text_for_lang(lang)

    return (
        build_intro_block(lang)
        + build_rules_block()
        + build_articles_block()
        + build_contract_annex_blocks(lang)   
        + build_signers_block()
        + build_input_structure_block()
        + build_task_block(template_text)
    )
# 4. PARTIAL PROMPTS FOR MULTI-PASS USE (contract / email / repair)
def build_contract_prompt(lang: str) -> str:
    template_text = _template_text_for_lang(lang)
    key_list = CONTRACT_BASE_KEYS_NL if lang == "nl" else CONTRACT_BASE_KEYS_EN

    return (
        build_intro_block(lang, key_list)
        + build_rules_block()
        + build_articles_block()
        + build_contract_annex_blocks(lang)
        + build_signers_block()
        + build_task_block(template_text)
    )

def build_email_prompt(output_lang: str, email_lang: str) -> str:
    """
    EMAIL prompt:
    - Schema keys follow output_lang (because template/output is fixed)
    - Email content may be in email_lang (different)
    - Model must write extracted values in output_lang
    """
    template_text = _template_text_for_lang(output_lang)
    key_list = EMAIL_CHANGE_KEYS_NL if output_lang == "nl" else EMAIL_CHANGE_KEYS_EN

    schedule_block = (
        EMAIL_SCHEDULE_DETECTION_BLOCK_NL
        if output_lang == "nl"
        else EMAIL_SCHEDULE_DETECTION_BLOCK_EN
    )

    output_lang_name = "Dutch" if output_lang == "nl" else "English"

    change_plan_block = CHANGE_PLAN_BLOCK_NL if output_lang == "nl" else CHANGE_PLAN_BLOCK_EN

    return (
        build_intro_block(output_lang, key_list)
        + build_rules_block()
        + LANGUAGE_NORMALIZATION_BLOCK.format(output_lang_name=output_lang_name)
        + EMAIL_SIGNER_RULE
        + TABLE_PATCH_BLOCK
        + schedule_block
        + build_email_annex_blocks(output_lang)
        + change_plan_block
        + build_input_structure_block()
        + build_task_block(template_text)
    )

def build_amendment_prompt(lang: str) -> str:
    """
    PROMPT FOR PREVIOUS-AMENDMENT BASELINE EXTRACTION.
    Behaves like contract-mode but with NO annex summaries.
    """
    template_text = _template_text_for_lang(lang)
    key_list = CONTRACT_BASE_KEYS_NL if lang == "nl" else CONTRACT_BASE_KEYS_EN

    return (
        build_intro_block(lang, key_list)
        + build_rules_block()
        + AMENDMENT_BASELINE_BLOCK
        + build_signers_block()
        + build_input_structure_block()
        + build_task_block(template_text)
    )

def build_repair_prompt(lang: str) -> str:
    """
    REPAIR PASS:
    - You will be given the MERGED JSON (contract baseline + email changes).
    - Your job is to validate structure, fix signer splitting into the dedicated signer fields,
      and ensure all keys are present and non-null.
    """
    is_dutch = lang.lower() == "nl"
    lang_name = "Dutch" if is_dutch else "English"
    keys = ENTITY_KEYS_NL if is_dutch else ENTITY_KEYS_EN
    keys_json = json.dumps(keys, indent=2, ensure_ascii=False)

    return (
        f"You are a post-processing and validation assistant for contract amendment extraction in {lang_name}.\n"
        f"Below is the JSON schema you MUST respect (all keys, no more, no less):\n{keys_json}\n"
        + GENERAL_RULES_BLOCK
        + SIGNERS_BLOCK
        + REPAIR_BLOCK.replace("keys_json", "the JSON schema above")
    )



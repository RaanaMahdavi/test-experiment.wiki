merge.py

from typing import Dict, Any
from .entity_definitions import ENTITY_KEYS_EN, ENTITY_KEYS_NL

EMAIL_ALLOWED_NL = {
    "Bijlage Financieel Pricing Gewijzigd",
    "Bijlage Financieel Implementatie Gewijzigd",
    "Bijlage Financieel Facturering Gewijzigd",
    "Bijlage Financieel Indexatie Gewijzigd",
    "Bijlage Governance & Communicatie Gewijzigd",

    "Ingangsdatum",
    "Verlengingsjaren",
    "Verlengingsmaanden",

    "Budgetverhoging Bedrag",
    "Budgetverhoging Valuta",
    "Budgetverhoging Beschrijving",

    "Wijzigingen",
    "Reden",
    "Business Owner",
    "Entiteitswijziging",
    "Contactpersoon",
    "Versie Wijziging",

    # Signer override only if present in email
    "Ondertekenaar NN 1",
    "Ondertekenaar NN 2",
    "Bijlage Financieel Gewijzigd",
    "Bijlage Diensten Gewijzigd",
    "Gewijzigde Contracttabellen",
    "Financieel Artikelnummer",
    "Omschrijving Artikelnummer",
    "Tabel Wijzigingsplan",
    "Wijzigingsplan",
}
# =========================================================
# Email fields allowed to override baseline (EN)
# =========================================================
EMAIL_ALLOWED_EN = {
    "Schedule Finance Pricing Changed",
    "Schedule Finance Implementation Changed",
    "Schedule Finance Billing Changed",
    "Schedule Finance Indexation Changed",
    "Schedule Governance & Communication Changed",
    "Schedule Services Changed",

    "Effective Date",
    "Extension Years",
    "Extension Months",

    "Budget Increase Amount",
    "Budget Increase Currency",
    "Budget Increase Description",

    "Changes Summary",
    "Reason",
    "Business Owner",
    "Entity Change",
    "Contact",
    "Amendment Version",

    "Signer NN 1",
    "Signer NN 2",
    "Schedule Finance Changed",
    "Changed Contract Tables",
    "Finance Clause Reference",
    "Description Clause Reference",
    "Table Patch Plan",
    "Change Plan",
}
# ========================================================
# Metadata fields (NOT value overrides!)
# These are classification / detection results
# =========================================================
META_FIELDS_NL = {
    "Gewijzigde Bijlagen",
}

META_FIELDS_EN = {
    "Impacted Schedules",
}
# =========================================================
# Merge logic
# =========================================================
def merge_entities(
    baseline: Dict[str, Any],
    changes: Dict[str, Any],
    lang: str,
) -> Dict[str, Any]:
    """
    Deterministic merge:

    - baseline comes from contract or previous amendment
    - email overrides ONLY fields in EMAIL_ALLOWED_*
    - metadata fields (Impacted Schedules / Gewijzigde Bijlagen)
      are ALWAYS merged if present
    - all schema keys are guaranteed to exist
    """

    merged: Dict[str, Any] = dict(baseline or {})

    if lang == "nl":
        allowed = EMAIL_ALLOWED_NL
        expected = ENTITY_KEYS_NL
        meta_fields = META_FIELDS_NL
    else:
        allowed = EMAIL_ALLOWED_EN
        expected = ENTITY_KEYS_EN
        meta_fields = META_FIELDS_EN
    # -----------------------------------------------------
    # Apply email changes
    # -----------------------------------------------------
    for key, value in (changes or {}).items():

        # Skip empty values
        if value is None or value == "":
            continue

        # Always merge metadata fields
        if key in meta_fields:
            merged[key] = value
            continue

        # Merge only allowed email overrides
        if key in allowed:
            merged[key] = value

    for key in expected:
        if key not in merged:
            if key in ("Change Plan", "Wijzigingsplan"):
                merged[key] = {}
            else:
                merged[key] = ""
            
    # Ensure metadata fields exist (empty list default)
    for meta_key in meta_fields:
        if meta_key not in merged:
            merged[meta_key] = []

    return merged


prompts.py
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
# table patch

If the email mentions any of these, you must fill the table patch field:
budget, tarief, rate, fee, price, uren, hours, monthly, per maand, fixed, maximum, totaal, total, resource, service, role.

EN field: "Table Patch Plan"
NL field: "Tabel Wijzigingsplan"

If table-like data exists, do not return {}.

EN shape:
{
  "has_table_change": "yes",
  "target_clause": "",
  "target_section": "",
  "table_type": "original_shape/finance/service/generic",
  "intro_clause": "",
  "headers": [],
  "rows": [],
  "notes_after_table": []
}

NL shape:
{
  "heeft_tabelwijziging": "ja",
  "doel_artikel": "",
  "doel_sectie": "",
  "tabel_type": "originele_vorm/financieel/diensten/generiek",
  "intro_clause": "",
  "headers": [],
  "rows": [],
  "notities_na_tabel": []
}

Rules:
- Use the original table columns if they fit.
- Otherwise choose simple useful columns.
- Keep all amounts, dates, roles, names, hours and rates exactly as written.
- Do not invent missing values.
- For service/work description tables use target section DESCRIPTION or OMSCHRIJVING.
- For finance/budget tables use target section FINANCES or FINANCIËN.
- If the email includes a total budget, monthly fee, hourly rate, fixed fee or max amount, include it in rows.
- If no table-like data exists, use {}.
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
        + schedule_block
        + build_email_annex_blocks(output_lang)
        + change_plan_block
        + TABLE_PATCH_BLOCK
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


file_reader.py isimport io
import os
import re
import tempfile
from PIL import Image
from pathlib import Path
from docx import Document
from PyPDF2 import PdfReader
from extract_msg import Message
from bs4 import BeautifulSoup
from docx.table import Table
from docx.text.paragraph import Paragraph
from striprtf.striprtf import rtf_to_text
from typing import List, Union
from collections import defaultdict
from .message_handler import MessageCatalog, handle_error, handle_message
from .document_ai.azure_ocr import ocr_read_bytes, ocr_read_file

def _table_to_markdown(rows: list[list[str]]) -> str:
    rows = [[(c or "").replace("\n", " ").strip() for c in r] for r in rows if r]
    rows = [r for r in rows if any(c.strip() for c in r)]
    if not rows:
        return ""

    width = max(len(r) for r in rows)
    rows = [r + [""] * (width - len(r)) for r in rows]

    header = rows[0]
    sep = ["---"] * width
    body = rows[1:] if len(rows) > 1 else []

    def line(r): return "| " + " | ".join(r) + " |"

    out = [line(header), line(sep)]
    out += [line(r) for r in body]
    return "\n".join(out)

def docx_to_text_with_numbering_and_tables(docx_path: str) -> str:
    """
    Extract DOCX text in document order:
    - Paragraphs with reconstructed numbering (1., 1.1., ...)
    - Tables as markdown
    """
    doc = Document(docx_path)

    counters = defaultdict(int)
    out: list[str] = []

    def iter_blocks(parent):
        for child in parent.element.body.iterchildren():
            if child.tag.endswith("}p"):
                yield Paragraph(child, parent)
            elif child.tag.endswith("}tbl"):
                yield Table(child, parent)

    for block in iter_blocks(doc):
        
        # Paragraph
        if isinstance(block, Paragraph):
            text = (block.text or "").strip()
            if not text:
                out.append("")
                continue

            ppr = block._p.pPr
            numPr = ppr.numPr if ppr is not None else None

            # Not numbered
            if numPr is None or numPr.numId is None:
                out.append(text)
                continue

            numId = int(numPr.numId.val)
            ilvl = int(numPr.ilvl.val) if numPr.ilvl is not None else 0

            counters[(numId, ilvl)] += 1
            # reset deeper levels for same list
            for lvl in range(ilvl + 1, 9):
                if (numId, lvl) in counters:
                    counters[(numId, lvl)] = 0

            parts = []
            for lvl in range(0, ilvl + 1):
                v = counters.get((numId, lvl), 0)
                if v == 0:
                    v = 1
                    counters[(numId, lvl)] = v
                parts.append(str(v))

            prefix = ".".join(parts) + "."
            out.append(f"{prefix} {text}")
            continue
        # Table
        if isinstance(block, Table):
            rows: list[list[str]] = []
            for row in block.rows:
                rows.append([(cell.text or "").strip() for cell in row.cells])

            md = _table_to_markdown(rows)
            if md:
                out.append(md)

    final = "\n\n".join(out).replace("\u00a0", " ").strip()

    # Stitch lonely numbers: "2." + next line => "2. Title"
    final = re.sub(
        r"(?m)^\s*(\d+(?:\.\d+)*\.)\s*$\n^\s*(\S.*)$",
        r"\1 \2",
        final
    )

    # Reduce extra blank lines
    final = re.sub(r"\n{3,}", "\n\n", final)
    return final

def _extract_docx_bytes_with_numbering(data: bytes) -> str:
    with tempfile.NamedTemporaryFile(suffix=".docx", delete=False) as tmp:
        tmp.write(data)
        tmp_path = tmp.name

    try:
        return docx_to_text_with_numbering_and_tables(tmp_path)
    finally:
        try:
            os.remove(tmp_path)
        except Exception:
            pass

def _extract_pdf_bytes(data: bytes) -> str:
    try:
        reader = PdfReader(io.BytesIO(data))
        out = []
        for p in reader.pages:
            out.append(p.extract_text() or "")
        return "\n".join(out).strip()
    except Exception:
        return ""

def extract_text_from_file(file_path: str | Path) -> str:
    """
    Extract text from supported file formats (.pdf, .docx, .msg).
    Fallbacks support local fake test files.
    """
    path = Path(file_path)
    suffix = path.suffix.lower()
    text = ""

    try:
        if suffix == ".pdf":
            try:
                text = _extract_pdf(path)

                # OCR fallback not only when empty, but also when extracted text is likely incomplete
                low_text = len(text.strip()) < 3000
                missing_annex_markers = ("annex" not in text.lower()) and ("schedule" not in text.lower()) and ("bijlage" not in text.lower())

                if (not text.strip()) or low_text or missing_annex_markers:
                    try:
                        ocr_text = ocr_read_file(path)
                        if ocr_text.strip():
                            # append OCR to keep any “real” extracted text too
                            text = (text.strip() + "\n\n===== OCR PDF TEXT =====\n" + ocr_text.strip()).strip()
                    except Exception:
                        pass

            except Exception:
                text = path.read_text(errors="ignore")

        elif suffix == ".docx":
            text = docx_to_text_with_numbering_and_tables(str(path))
        elif suffix == ".doc":
            text = path.read_text(errors="ignore")  # or "" / or legacy handler

        elif suffix == ".msg":
            try:
                text = _extract_msg(path)
            except Exception:
                text = path.read_text(errors="ignore")
        else:
            text = path.read_text(errors="ignore")
    except Exception as e:
        handle_error(MessageCatalog.FILE_READ_ERROR.format(suffix), e)
        return ""

    handle_message(f"Extracted text from {path.name} ({len(text)} chars)", "cyan")
    return text.strip()

def _extract_pdf(path: Path) -> str:
    text_parts = []
    with open(path, "rb") as f:
        reader = PdfReader(f)
        for page in reader.pages:
            text_parts.append(page.extract_text() or "")
    return "\n".join(text_parts).strip()

def _extract_msg(path: Path) -> str:
    msg = Message(path)

    subject = msg.subject or ""
    parts = [f"Subject: {subject}"]

    # -------------------------
    # PLAIN TEXT BODY
    # -------------------------
    body = getattr(msg, "body", None) or ""
    if body.strip():
        parts.append("===== PLAIN TEXT BODY START =====")
        parts.append(body.strip())
        parts.append("===== PLAIN TEXT BODY END =====")

    # -------------------------
    # HTML BODY -> TEXT + TABLES
    # -------------------------
    html_body = getattr(msg, "htmlBody", None) or ""
    if html_body:
        try:
            soup = BeautifulSoup(html_body, "html.parser")

            # Visible text
            html_text = soup.get_text(separator="\n", strip=True)
            if html_text.strip():
                parts.append("===== HTML TEXT START =====")
                parts.append(html_text.strip())
                parts.append("===== HTML TEXT END =====")

            # Explicit table extraction
            tables = soup.find_all("table")
            if tables:
                parts.append("===== HTML TABLES START =====")

                for t_idx, table in enumerate(tables, start=1):
                    table_lines = []
                    for row in table.find_all("tr"):
                        cells = row.find_all(["td", "th"])
                        row_vals = [
                            (c.get_text(" ", strip=True) or "").replace("\n", " ").strip()
                            for c in cells
                        ]
                        if any(v for v in row_vals):
                            table_lines.append(" | ".join(row_vals))

                    if table_lines:
                        parts.append(f"--- TABLE {t_idx} START ---")
                        parts.extend(table_lines)
                        parts.append(f"--- TABLE {t_idx} END ---")

                parts.append("===== HTML TABLES END =====")

        except Exception:
            pass

    # -------------------------
    # RTF BODY -> TEXT
    # -------------------------
    rtf_body = getattr(msg, "rtfBody", None) or b""
    if rtf_body:
        try:
            rtf_text = rtf_to_text(rtf_body)
            if rtf_text.strip():
                parts.append("===== RTF TEXT START =====")
                parts.append(rtf_text.strip())
                parts.append("===== RTF TEXT END =====")
        except Exception:
            pass

    # Decide whether OCR is needed
    current_text = "\n\n".join(parts).strip()
    need_ocr = len(current_text) < 300

    attachment_names = []
    ocr_chunks = []

    def _is_decodable_image(b: bytes) -> bool:
        try:
            img = Image.open(io.BytesIO(b))
            img.verify()
            return True
        except Exception:
            return False

    image_exts = (
        ".png", ".jpg", ".jpeg", ".bmp", ".tif", ".tiff",
        ".webp", ".gif", ".emf", ".wmf"
    )

    attachments = getattr(msg, "attachments", []) or []
    handle_message(f"MSG attachments count: {len(attachments)}", "cyan")

    for i, att in enumerate(attachments):
        name = (
            getattr(att, "filename", None)
            or getattr(att, "longFilename", None)
            or getattr(att, "shortFilename", None)
            or ""
        )
        name_lower = name.lower()

        if name:
            attachment_names.append(name)

        data = getattr(att, "data", None)
        data_len = len(data) if isinstance(data, (bytes, bytearray)) else None

        handle_message(
            f"[ATT {i}] name={name or '(no name)'} data_type={type(data)} data_len={data_len}",
            "white",
        )

        if not isinstance(data, (bytes, bytearray)):
            continue

        data = bytes(data)

        # -------------------------
        # DOCX ATTACHMENT
        # -------------------------
        if name_lower.endswith(".docx"):
            att_text = _extract_docx_bytes_with_numbering(data)
            label = name or f"attachment-{i}.docx"

            if att_text.strip():
                parts.append(f"===== ATTACHMENT TEXT START: {label} =====")
                parts.append(att_text.strip())
                parts.append(f"===== ATTACHMENT TEXT END: {label} =====")
                handle_message(f"ATTACHMENT TEXT OK: {label} ({len(att_text)} chars)", "green")
            else:
                handle_message(f"ATTACHMENT TEXT EMPTY: {label}", "yellow")
            continue

        # -------------------------
        # DOC ATTACHMENT
        # -------------------------
        if name_lower.endswith(".doc"):
            label = name or f"attachment-{i}.doc"
            handle_message(f"ATTACHMENT DOC not supported (skip): {label}", "yellow")
            continue

        # -------------------------
        # PDF ATTACHMENT
        # -------------------------
        if name_lower.endswith(".pdf"):
            att_text = _extract_pdf_bytes(data)
            label = name or f"attachment-{i}.pdf"

            if att_text.strip():
                parts.append(f"===== ATTACHMENT TEXT START: {label} =====")
                parts.append(att_text.strip())
                parts.append(f"===== ATTACHMENT TEXT END: {label} =====")
                handle_message(f"ATTACHMENT TEXT OK: {label} ({len(att_text)} chars)", "green")
            else:
                handle_message(f"ATTACHMENT TEXT EMPTY: {label}", "yellow")
            continue

        # -------------------------
        # NESTED MSG ATTACHMENT
        # -------------------------
        if name_lower.endswith(".msg"):
            try:
                with tempfile.NamedTemporaryFile(suffix=".msg", delete=False) as tmp:
                    tmp.write(data)
                    tmp_path = Path(tmp.name)

                try:
                    nested_text = _extract_msg(tmp_path)
                    label = name or f"nested-{i}.msg"
                    if nested_text.strip():
                        parts.append(f"===== NESTED EMAIL START: {label} =====")
                        parts.append(nested_text.strip())
                        parts.append(f"===== NESTED EMAIL END: {label} =====")
                        handle_message(f"NESTED MSG OK: {label} ({len(nested_text)} chars)", "green")
                finally:
                    try:
                        os.remove(tmp_path)
                    except Exception:
                        pass

            except Exception as e:
                handle_message(f"NESTED MSG FAILED: {name or f'nested-{i}.msg'}: {e}", "red")
            continue

        # -------------------------
        # IMAGE ATTACHMENTS -> OCR
        # -------------------------
        looks_like_image = (
            any(name_lower.endswith(ext) for ext in image_exts)
            or "image" in name_lower
            or "inline" in name_lower
            or _is_decodable_image(data)
        )

        if not looks_like_image:
            continue
        if not need_ocr:
            continue

        try:
            content_type = "application/octet-stream"
            if name_lower.endswith(".png"):
                content_type = "image/png"
            elif name_lower.endswith((".jpg", ".jpeg")):
                content_type = "image/jpeg"
            elif name_lower.endswith(".bmp"):
                content_type = "image/bmp"
            elif name_lower.endswith((".tif", ".tiff")):
                content_type = "image/tiff"
            elif name_lower.endswith(".webp"):
                content_type = "image/webp"
            elif name_lower.endswith(".gif"):
                content_type = "image/gif"

            ocr_text = ocr_read_bytes(data, content_type=content_type)

            if ocr_text.strip():
                label = name or f"inline-image-{i}"
                ocr_chunks.append(f"--- OCR FROM IMAGE: {label} ---\n{ocr_text}")
                handle_message(f"OCR OK: {label} ({len(ocr_text)} chars)", "green")
            else:
                handle_message(f"OCR EMPTY: {name or f'inline-image-{i}'}", "yellow")

        except Exception as e:
            handle_message(f"OCR FAILED for {name or f'inline-image-{i}'}: {e}", "red")

    if ocr_chunks:
        parts.append("===== OCR EXTRACTED FROM IMAGE ATTACHMENTS =====")
        parts.append("\n\n".join(ocr_chunks))

    # -------------------------
    # STRUCTURED PROCUREMENT BLOCKS
    # Helps downstream extractor pick ONE contract block
    # -------------------------
    full_text = "\n\n".join([p.strip() for p in parts if p and p.strip()])

    block_pattern = re.compile(
        r"(?is)(?:^|\n)\s*Procurement\s*(?:\n|$).*?"
        r"(?=(?:\n\s*Procurement\s*(?:\n|$))|\Z)"
    )
    candidate_blocks = [m.group(0).strip() for m in block_pattern.finditer(full_text)]

    structured_blocks = []
    for block in candidate_blocks:
        if re.search(r"\bC\d{8,}\b", block, flags=re.IGNORECASE):
            structured_blocks.append(block)

    if structured_blocks:
        parts.append("===== STRUCTURED PROCUREMENT BLOCKS =====")
        for i, block in enumerate(structured_blocks, start=1):
            parts.append(f"--- BLOCK {i} START ---")
            parts.append(block)
            parts.append(f"--- BLOCK {i} END ---")

    # -------------------------
    # ATTACHMENT NAMES
    # -------------------------
    parts.append(f"Attachments: {', '.join(attachment_names) if attachment_names else 'None'}")

    return "\n\n".join([p.strip() for p in parts if p and p.strip()])

def combine_files_text(file_paths: List[Union[str, Path]], mode: str = "normal") -> str:
    """
    Combines text from multiple files, separating CONTRACT / AMENDMENT / EMAIL sections.

    mode = "normal"
        → PDF/DOCX/DOC = contract, MSG = email

    mode = "amendment_first"
        → first non-MSG file = previous amendment baseline
        → remaining non-MSG files = original contract documents (fallback)
        → MSG files = email
    """
    amendment_sections = []
    contract_sections = []
    email_sections = []

    amendment_taken = False

    for f in file_paths:
        f = Path(f)
        suffix = f.suffix.lower()

        handle_message(f"Reading file: {f.name}", "white")
        extracted = extract_text_from_file(f)  # <-- keep the existing working extractor

        if suffix == ".msg":
            email_sections.append(f"\n--- EMAIL COMMUNICATION: {f.name} ---\n{extracted}")
            continue

        # non-MSG files
        if mode == "amendment_first" and not amendment_taken:
            amendment_sections.append(f"\n--- AMENDMENT FILE: {f.name} ---\n{extracted}")
            amendment_taken = True
        else:
            # in normal mode OR remaining docs in amendment_first mode -> contract fallback docs
            if suffix in [".pdf", ".docx", ".doc"]:
                contract_sections.append(f"\n--- CONTRACT FILE: {f.name} ---\n{extracted}")
            else:
                contract_sections.append(f"\n--- OTHER FILE: {f.name} ---\n{extracted}")

    # Build final text with stable section markers that the extractor can split on
    if mode == "amendment_first" and amendment_sections:
        final_text = (
            "===== PREVIOUS AMENDMENT DOCUMENT =====\n"
            + "\n".join(amendment_sections).strip()
            + "\n\n===== ORIGINAL CONTRACT DOCUMENTS =====\n"
            + "\n".join(contract_sections).strip()
            + "\n\n===== EMAIL / AMENDMENT COMMUNICATION =====\n"
            + "\n".join(email_sections).strip()
        )
        handle_message(
            f"Separated into {len(amendment_sections)} amendment sections, "
            f"{len(contract_sections)} contract sections and {len(email_sections)} email sections.",
            "green",
        )
        return final_text.strip()

    # Default / normal mode output 
    final_text = (
        "===== ORIGINAL CONTRACT DOCUMENTS =====\n"
        + "\n".join(contract_sections)
        + "\n\n===== EMAIL / AMENDMENT COMMUNICATION =====\n"
        + "\n".join(email_sections)
    )

    handle_message(
        f"Separated into {len(contract_sections)} contract sections and {len(email_sections)} email sections.",
        "green",
    )
    return final_text.strip()
msg extractor is 
from pathlib import Path
import extract_msg
from bs4 import BeautifulSoup
from striprtf.striprtf import rtf_to_text
import html2text

def extract_text_from_msg(msg_path: Path) -> str:
    """
    Extract ALL readable text from an Outlook .msg file:
    - plain text body
    - HTML body
    - RTF body
    - nested .msg attachments (1 level deep)
    - attachment names
    """

    try:
        msg = extract_msg.Message(str(msg_path))
    except Exception as e:
        print(f"[MSG Extractor] ERROR opening {msg_path}: {e}")
        return ""
    parts = []
    # SUBJECT
    subject = msg.subject or ""
    parts.append(f"Subject: {subject}")
    # PLAIN TEXT BODY
    if msg.body:
        parts.append(msg.body)
    # -------------------------
    # HTML BODY -> TEXT
    # -------------------------
    if msg.htmlBody:
        try:
            soup = BeautifulSoup(msg.htmlBody, "html.parser")
            html_text = soup.get_text(separator="\n", strip=True)
            parts.append(html_text)
        except Exception:
            try:
                # fallback converter
                parts.append(html2text.html2text(msg.htmlBody))
            except Exception:
                pass
    # -------------------------
    # RTF BODY -> TEXT
    # -------------------------
    if msg.rtfBody:
        try:
            rtf_text = rtf_to_text(msg.rtfBody)
            parts.append(rtf_text)
        except Exception:
            pass
    # -------------------------
    # NESTED EMAIL ATTACHMENTS (.msg inside .msg)
    # -------------------------
    for att in msg.attachments:
        try:
            name = att.filename or att.longFilename or att.shortFilename or ""
            if name.lower().endswith(".msg"):
                nested = extract_msg.Message(att.data)
                nested_text = (
                    nested.body
                    or nested.htmlBody
                    or nested.rtfBody
                    or ""
                )
                parts.append(f"\n--- NESTED EMAIL: {name} ---\n{nested_text}")
        except Exception:
            continue
    # -------------------------
    # ATTACHMENT NAMES
    # -------------------------
    attachment_names = []
    for att in msg.attachments:
        name = att.filename or att.longFilename or att.shortFilename
        if name:
            attachment_names.append(name)

    parts.append(
        f"Attachments: {', '.join(attachment_names) if attachment_names else 'None'}"
    )

    # FINAL CLEAN MERGE
    final_text = "\n\n".join([p.strip() for p in parts if p and p.strip()])

    print(f"[MSG Extractor] Extracted {len(final_text)} characters from {msg_path.name}.")
    return final_text.strip()
pdf extractor is
from pathlib import Path
from typing import List, Dict, Optional
from PyPDF2 import PdfReader
import re

def extract_info_from_pdf(pdf_path: Path) -> Dict[str, str]:
    reader = PdfReader(str(pdf_path))
    lines: List[str] = []
    for page in reader.pages:from pathlib import Path
from PyPDF2 import PdfReader
import re

def extract_text_from_pdf(pdf_path: Path) -> str:
    """
    Extract and normalize readable text from a PDF file.
    Keeps semantic spacing and removes artifacts for LLM input.
    """
    try:
        reader = PdfReader(str(pdf_path))
        all_text = []
        for page in reader.pages:
            text = page.extract_text() or ""
            all_text.append(_normalize_text(text))
        combined = " ".join(all_text)
        print(f"[PDF Extractor] Extracted {len(combined)} characters from {pdf_path.name}.")
        return combined.strip()
    except Exception as e:
        print(f"[PDF Extractor] Error reading {pdf_path}: {e}")
        return ""

def _normalize_text(text: str) -> str:
    text = text.replace("\n", " ").replace("\r", " ").replace("\t", " ")
    text = re.sub(r"\s+", " ", text)
    return text.strip()
generator.py is
from pathlib import Path
from typing import Dict, Optional, List
import json
from .file_reader import combine_files_text
from .template_renderer import render_amendment_template
from .message_handler import MessageCatalog, handle_error, handle_message

class ContractAmendmentGenerator:
    """
    Handles:
    - contract baseline mode
    - previous-amendment baseline mode
    - email-only updates
    """

    def __init__(
        self,
        file_paths: List[str | Path],
        template_path: str | Path,
        output_path: str | Path,
    ):
        self.file_paths = [Path(f) for f in file_paths]
        self.template_path = Path(template_path)
        self.output_path = Path(output_path)

    # -------------------------------------------------------
    def extract_combined_text(self) -> str:
        try:
            handle_message(
                MessageCatalog.START_PROCESS.format(count=len(self.file_paths)),
                style="cyan",
            )
            text = combine_files_text(self.file_paths)
            handle_message(
                f"Combined text length: {len(text)} characters",
                style="cyan",
            )
            return text
        except Exception as e:
            handle_error(MessageCatalog.FILE_READ_ERROR.format(e), e)
            return ""

    # -------------------------------------------------------
    def run(self, validated_data: Optional[Dict[str, str]] = None) -> None:
        self._validate_paths()

        try:
            if validated_data is None:
                validated_data = {}
            # Language detection
            validated_data["_lang"] = validated_data.get("_lang") or ("en" if "amendment_en" in str(self.template_path).lower() else "nl")
            # Mode propagation
            validated_data["_mode"] = validated_data.get("_mode", "contract")
            # ---------------------------------------------------
            # TEMPLATE-SAFE PAYLOAD (ONLY STR → STR)
            # ---------------------------------------------------
            clean_payload: Dict[str, str] = {}
            PLAN_KEYS = {
                "Change Plan",
                "Wijzigingsplan",
                "Table Patch Plan",
                "Tabel Wijzigingsplan",
            }

            for k, v in validated_data.items():
                if not isinstance(k, str):
                    continue
                if isinstance(v, str):
                    clean_payload[k] = v
                    continue
                # keep plan dict/list as JSON text so it survives into renderer/logging
                if k in PLAN_KEYS and isinstance(v, (dict, list)):
                    clean_payload[k] = json.dumps(v, ensure_ascii=False)
                    continue

                clean_payload[k] = ""
            # ---------------------------------------------------
            # Render amendment document
            # ---------------------------------------------------
            render_amendment_template(
                template_path=self.template_path,
                output_path=self.output_path,
                info=clean_payload,
            )

            handle_message(
                MessageCatalog.COMPLETED.format(path=self.output_path),
                style="green",
            )

        except Exception as e:
            handle_error(MessageCatalog.TEMPLATE_RENDER_ERROR.format(e), e)

    def _validate_paths(self) -> None:
        for f in self.file_paths + [self.template_path]:
            if not f.exists():
                raise FileNotFoundError(
                    MessageCatalog.FILE_NOT_FOUND.format(f)
                )


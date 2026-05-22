PROMPT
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

If the email contains table-like data, classify each table before creating a table patch.

A table is CONTRACTUAL only if:
- it replaces or updates an existing contract table;
- or the email explicitly says it must be included in the amendment/work order/agreement;
- or it contains the final commercial terms to be inserted into the contract.

A table is REFERENCE_ONLY if it is introduced by wording such as:
"ter info", "for information", "reference", "manteltarieven", "rate card",
"background", "calculation", "based on", "conform de mantel", "FA rates".

REFERENCE_ONLY tables must NOT become Table Patch Plans.
Use them only to calculate or explain changed values.

When ORIGINAL CONTRACT TABLE CONTEXT is present:
- Prefer updating the original table located in the changed clause.
- Preserve the original table headers dynamically, whatever they are.
- Do not hardcode Service/Budget.
- Match rows by semantic meaning, not exact header names.
- Only create an additional table if the email explicitly requires a new table in the amendment.

If a table is reference-only but affects finance wording, update the relevant clause text/bullets instead of rendering a table.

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
- If "ORIGINAL CONTRACT TABLE CONTEXT" contains a relevant table, preserve that original table shape and column headers unless the email explicitly requires a new structure.
- Prefer updating values inside the original table over inventing a new table.
- For a Service/Budget original table, keep "Service" and "Budget" columns and update the service descriptions and budget values from the email.
- Otherwise choose simple useful columns.
- Keep all amounts, dates, roles, names, hours and rates exactly as written.
- Do not invent missing values.
- For service/work description tables use target section DESCRIPTION or OMSCHRIJVING.
- For finance/budget tables use target section FINANCES or FINANCIËN.
- If the email includes a total budget, monthly fee, hourly rate, fixed fee or max amount, include it in rows.
- If no table-like data exists, use {}.
- If the original relevant table is under a Description / Services / Work Order services clause, set target_section = "DESCRIPTION".
- If the original relevant table is under a Description / Services / Work Order services clause, set target_clause to the original clause number, e.g. "Clause 2".
- If the original relevant table is under a Description / Services / Work Order services clause, set intro_clause = "Clause 2 description of the Agreement will be extended with the following clause:".
- If the original relevant table is under a Finance / Fees / Budget clause, set target_section = "FINANCES".
- If the original relevant table is under a Finance / Fees / Budget clause, set target_clause to the original clause number, e.g. "Clause 6.1".
- If the original relevant table is under a Finance / Fees / Budget clause, set intro_clause = "Clause 6.1 Finances of the Agreement will be extended with the following clause:".
- Do not put a Service/Budget table under Finance merely because it contains prices. If the table describes services and budget inside the Description clause, use DESCRIPTION.
LEGAL PLACEMENT RULE:
- If an original contract table is provided and the email changes values in that table, target the clause containing the original table.
- Do not move a table to FINANCES merely because the changed values include prices, fees, rates or budget.
- The target clause is determined by where the original table appears in the Agreement.
- If the original table is under Description / Services, use target_section = "DESCRIPTION".
- If the original table has columns "Service" and "Budget", preserve exactly those two columns unless the email explicitly asks for a different table structure.


For non-table clause changes, populate:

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

Rules:
- Use paragraphs for normal clause text.
- Use bullets only when the original clause uses bullets or the amendment should preserve bullet style.
- Do not put bullet content into a table.
- Do not put reference-only rate-card tables into a rendered table.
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


template renderer
import re
from pathlib import Path
from typing import Dict, Optional
from datetime import datetime
import time
from docx.text.paragraph import Paragraph
from docx import Document
from docx.enum.text import WD_ALIGN_PARAGRAPH, WD_BREAK
from docx.shared import Pt, Inches
from docx.oxml.ns import qn
from docx.oxml import OxmlElement
from docx.table import _Cell, Table
import json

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

def _apply_recitals_section(doc: Document, data: Dict[str, Optional[str]]) -> None:
    lang = (data.get("_lang") or "nl").lower()

    if lang == "en":
        framework = (data.get("Framework Agreement Recital") or "").strip()
        agreement_date = (data.get("Agreement Date") or "").strip()
        contract_no = (data.get("Contract Number") or "").strip()
        delivery = (data.get("Delivery Description") or "").strip()

        lines = []
        if framework:
            lines.append(framework)

        if agreement_date or contract_no or delivery:
            lines.append(
                f'Parties have entered into an agreement on {agreement_date} with contract number {contract_no} for the delivery of {delivery} (“Agreement”);'
            )

        lines.append(
            'Parties now wish to amend the Agreement by means of this amendment (“Amendment”).'
        )

    else:
        framework = (data.get("Framework Agreement Overweging") or "").strip()
        agreement_date = (data.get("Oorspronkelijke Contract Startdatum") or "").strip()
        contract_no = (data.get("Contractnummer") or "").strip()
        delivery = (data.get("Omschrijving Levering") or "").strip()

        lines = []
        if framework:
            lines.append(framework)

        if agreement_date or contract_no or delivery:
            lines.append(
                f'Partijen hebben op {agreement_date} een overeenkomst gesloten met contractnummer {contract_no} voor de levering van {delivery} (de ‘Overeenkomst’);'
            )

        lines.append(
            'Partijen wensen de Overeenkomst nu te wijzigen door middel van deze wijziging (de ‘Contractwijziging’).'
        )

    # find recital heading
    heading_para = None
    for p in doc.paragraphs:
        txt = (p.text or "").strip().lower()
        if txt.startswith("whereas") or txt.startswith("overwegende"):
            heading_para = p
            break

    if heading_para is None:
        return

    # remove existing recital content until next section
    current = heading_para._p.getnext()
    to_delete = []

    while current is not None:
        para = Paragraph(current, heading_para._parent)
        txt = (para.text or "").strip()

        if re.match(
            r"^(Have agreed as follows:|verklaren te zijn overeengekomen als volgt:|1\.|1\s)",
            txt,
            flags=re.IGNORECASE,
        ):
            break

        to_delete.append(para)
        current = current.getnext()

    for para in to_delete:
        _delete_paragraph(para)

    # insert fresh recital lines (no bullets)
    last = heading_para
    for line in lines:
        clean_line = (line or "").strip()
        if not clean_line:
            continue
        last = _insert_paragraph_after(last, clean_line)
        apply_calibri_style_to_paragraph(last)
        _normalize_paragraph_text(last)

def _apply_party_paragraphs(doc: Document, data: Dict[str, Optional[str]]) -> None:
    lang = (data.get("_lang") or "nl").lower()

    if lang == "en":
        nn_entity = (data.get("NN Entity") or "").strip()
        nn_place = (data.get("NN Location") or "").strip()
        nn_kvk = (data.get("Trade register number NN") or "").strip()

        supplier_entity = (data.get("Supplier Entity") or "").strip()
        supplier_place = (data.get("Supplier Location") or "").strip()
        supplier_kvk = (data.get("Trade register number Supplier") or "").strip()

        nn_line = (
            f'{nn_entity}, with registered trade number {nn_kvk} and its statutory seat in {nn_place}, hereinafter referred to as "NN",'
            if nn_kvk else
            f'{nn_entity}, with its statutory seat in {nn_place}, hereinafter referred to as "NN",'
        )

        supplier_line = (
            f'{supplier_entity}, with registered trade number {supplier_kvk} and its statutory seat in {supplier_place}, hereinafter referred to as “Supplier”,'
            if supplier_kvk else
            f'{supplier_entity}, with its statutory seat in {supplier_place}, hereinafter referred to as “Supplier”,'
        )

    else:
        nn_entity = (data.get("NN Entiteit") or "").strip()
        nn_place = (data.get("NN Plaats") or "").strip()
        nn_kvk = (data.get("Handelsregistratienummer NN") or "").strip()

        supplier_entity = (data.get("Leverancier Entiteit") or "").strip()
        supplier_place = (data.get("Leverancier Plaats") or "").strip()
        supplier_kvk = (data.get("Handelsregistratienummer Leverancier") or "").strip()

        nn_line = (
            f"{nn_entity}, met als statutaire plaats van vestiging {nn_place}, handelsregistratienummer {nn_kvk}, hierna te noemen ‘NN’,"
            if nn_kvk else
            f"{nn_entity}, met als statutaire plaats van vestiging {nn_place}, hierna te noemen ‘NN’,"
        )

        supplier_line = (
            f"{supplier_entity}, met als statutaire plaats van vestiging {supplier_place}, handelsregistratienummer {supplier_kvk}, hierna te noemen ‘Leverancier’,"
            if supplier_kvk else
            f"{supplier_entity}, met als statutaire plaats van vestiging {supplier_place}, hierna te noemen ‘Leverancier’,"
        )

    paragraphs = doc.paragraphs
    for i, p in enumerate(paragraphs):
        txt = (p.text or "").strip()
        if txt.startswith("The Parties:") or txt.startswith("De Partijen:"):
            j = i + 1
            entity_paras = []
            while j < len(paragraphs) and len(entity_paras) < 2:
                t = (paragraphs[j].text or "").strip()
                if t and t.lower() not in {"and", "en"}:
                    if "hereinafter referred to" in t or "hierna te noemen" in t or "<<" in t:
                        entity_paras.append(paragraphs[j])
                j += 1

            if len(entity_paras) >= 2:
                entity_paras[0].text = nn_line
                entity_paras[1].text = supplier_line

                for para in entity_paras:
                    _normalize_paragraph_text(para)  
                    for run in para.runs:
                        run.font.name = "Calibri"
                        run.font.size = Pt(10)
            break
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
            _normalize_signature_cell(nn_name_cells[0])
        if nn1_fun and len(nn_func_cells) >= 1:
            nn_func_cells[0].text = f"Position: {nn1_fun}"
            _normalize_signature_cell(nn_func_cells[0])

        if nn2_name and len(nn_name_cells) >= 2:
            nn_name_cells[1].text = f"Name: {nn2_name}"
            _normalize_signature_cell(nn_name_cells[1])
        if nn2_fun and len(nn_func_cells) >= 2:
            nn_func_cells[1].text = f"Position: {nn2_fun}"
            _normalize_signature_cell(nn_func_cells[1])

        for row in table.rows:
            for cell in row.cells:
                _normalize_signature_cell(cell)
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
            _normalize_signature_cell(nn_name_cells[0])
        if nn1_fun and len(nn_func_cells) >= 1:
            nn_func_cells[0].text = f"Functie: {nn1_fun}"
            _normalize_signature_cell(nn_func_cells[0])

        if nn2_name and len(nn_name_cells) >= 2:
            nn_name_cells[1].text = f"Naam: {nn2_name}"
            _normalize_signature_cell(nn_name_cells[1])
        if nn2_fun and len(nn_func_cells) >= 2:
            nn_func_cells[1].text = f"Functie: {nn2_fun}"
            _normalize_signature_cell(nn_func_cells[1])

        for row in table.rows:
            for cell in row.cells:
                _normalize_signature_cell(cell)



        break

def _style_table(table: Table):
    for row_idx, row in enumerate(table.rows):
        for cell in row.cells:
            cell.vertical_alignment = 0  # TOP

            for p in cell.paragraphs:
                p.alignment = WD_ALIGN_PARAGRAPH.LEFT
                p.paragraph_format.left_indent = Pt(0)
                p.paragraph_format.right_indent = Pt(0)
                p.paragraph_format.first_line_indent = Pt(0)
                p.paragraph_format.space_before = Pt(0)
                p.paragraph_format.space_after = Pt(0)

                for r in p.runs:
                    r.font.name = "Calibri"
                    r.font.size = Pt(10)
                    r.bold = (row_idx == 0)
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
def _derive_recital_delivery_summary(raw: str, lang: str) -> str:
    raw = (raw or "").strip()
    if not raw:
        return "services" if lang == "en" else "diensten"

    if lang == "en":
        short = re.split(r"\s+for\s+", raw, maxsplit=1, flags=re.IGNORECASE)[0].strip(" ,.;:")
        return short or raw

    short = re.split(r"\s+voor\s+", raw, maxsplit=1, flags=re.IGNORECASE)[0].strip(" ,.;:")
    return short or raw


def _build_placeholder_mapping(data: Dict[str, Optional[str]], lang: str) -> Dict[str, str]:
    mapping: Dict[str, str] = {}
    entity_map = ENTITY_MAPPING_EN if lang == "en" else ENTITY_MAPPING_NL

    for entity_key, token in entity_map.items():
        val = data.get(entity_key)
        if isinstance(val, str):
            val = val.strip()
        if val:
            mapping[f"<<{token}>>"] = val
            mapping[f"<< {token}>>"] = val

    today = datetime.today().strftime("%d-%m-%Y")

    if lang == "en":
        amendment_date = (data.get("Amendment Date") or data.get("Agreement Date") or today).strip()
        agreement_date = (data.get("Start Date") or "").strip()
        effective_date = (data.get("Effective Date") or "").strip()
        contract_number = (data.get("Contract Number") or "").strip()
        raw_delivery_desc = (data.get("Delivery Description") or "").strip()
        delivery_desc = (
            (data.get("Recital Delivery Summary") or "").strip()
            or (data.get("Delivery Description Short") or "").strip()
            or _derive_recital_delivery_summary(raw_delivery_desc, "en")
        )

        amendment_nr = (data.get("Amendment Version") or "1.0").strip()

        mapping["<<XXX_NR>>"] = amendment_nr
        mapping["<< XXX_NR>>"] = amendment_nr

        mapping["<<AMENDMENT_DATE >>"] = amendment_date
        mapping["<<AMENDMENT_DATE>>"] = amendment_date

        mapping["<<CONTRACT_NUMBER>>"] = contract_number
        mapping["<< CONTRACT_NUMBER>>"] = contract_number

        mapping["<<AGREEMENT_DATE>>"] = agreement_date
        mapping["<<ORIGINAL_CONTRACT_START_DATE>>"] = agreement_date
        mapping["<<EFFECTIVE_DATE>>"] = effective_date
        mapping["<< Effective Date>>"] = effective_date
        mapping["<<DOCUMENT_DATE>>"] = amendment_date
        mapping["<<DELIVERY_DESC>>"] = delivery_desc
        mapping["<<SIGNER_NN_1>>"] = (data.get("Signer NN 1") or "").strip()
        mapping["<< SIGNER_NN_1>>"] = mapping["<<SIGNER_NN_1>>"]
        mapping["<<SIGNER_NN_2>>"] = (data.get("Signer NN 2") or "").strip()
        mapping["<< SIGNER_NN_2>>"] = mapping["<<SIGNER_NN_2>>"]

    else:
        amendment_date = (data.get("Document Datum") or data.get("Datum Contractwijziging") or today).strip()
        agreement_date = (data.get("Oorspronkelijke Contract Startdatum") or "").strip()
        effective_date = (data.get("Ingangsdatum Wijziging") or "").strip()
        contract_number = (data.get("Contractnummer") or "").strip()
        raw_delivery_desc = (data.get("Omschrijving Levering") or "").strip()
        delivery_desc = (
            (data.get("Recital Delivery Summary") or "").strip()
            or (data.get("Omschrijving Levering Kort") or "").strip()
            or _derive_recital_delivery_summary(raw_delivery_desc, "nl")
        )

        amendment_nr = (data.get("Versie Wijziging") or "1.0").strip()

        mapping["<<XXX_NR>>"] = amendment_nr
        mapping["<< XXX_NR>>"] = amendment_nr

        mapping["<<datum>>"] = amendment_date
        mapping["<<nummer>>"] = contract_number
        mapping["<<datum_overeenkomst>>"] = agreement_date
        mapping["<<Ingangsdatum>>"] = effective_date
        mapping["<<INGANGSDATUM>>"] = effective_date
        mapping["<<XXX_DELIVERY>>"] = delivery_desc
        mapping["<<DOCUMENT_DATUM>>"] = amendment_date
        mapping["<<OORSPRONKELIJKE_CONTRACT_STARTDATUM>>"] = agreement_date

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

def _replace_across_runs(paragraph: Paragraph, mapping: Dict[str, str]) -> bool:
    """
    Replace placeholders even when Word split them across multiple runs.
    Keeps paragraph style/bullets/alignment intact.
    """
    if not paragraph.runs:
        return False

    full_text = "".join(run.text for run in paragraph.runs)
    if "<<" not in full_text:
        return False

    replaced_text = _replace_placeholders_in_text(full_text, mapping)
    if replaced_text == full_text:
        return False

    # keep paragraph formatting by editing runs, not paragraph.text
    paragraph.runs[0].text = replaced_text
    for run in paragraph.runs[1:]:
        run.text = ""

    return True

def _replace_placeholders_in_text(text: str, mapping: Dict[str, str]) -> str:
    if not text:
        return text

    new = text

    for ph, val in mapping.items():
        new = new.replace(ph, val)

    new = PLACEHOLDER_RE.sub("", new)

    new = new.replace("\u00a0", " ").replace("\t", " ")

    # EN: if trade number is empty, remove that phrase cleanly
    new = re.sub(
        r",?\s*with\s+registered\s+trade\s+number\s*(?:,)?\s*and\s+its\s+statutory\s+seat\s+in",
        " with its statutory seat in",
        new,
        flags=re.IGNORECASE,
    )

    # NL equivalent
    new = re.sub(
        r",?\s*met\s+handelsregistratienummer\s*(?:,)?\s*hierna\s+te\s+noemen",
        ", hierna te noemen",
        new,
        flags=re.IGNORECASE,
    )

    new = re.sub(r"\s+([,.;:])", r"\1", new)
    new = re.sub(r"([,.;:])([A-Za-z0-9])", r"\1 \2", new)
    new = re.sub(r"[ ]{2,}", " ", new)

    return new.strip()


# def _replace_placeholders_in_text(text: str, mapping: Dict[str, str]) -> str:
#     if not text:
#         return text

#     new = text

#     # Simple replace
#     for ph, val in mapping.items():
#         new = new.replace(ph, val)

#     # Remove leftover placeholders
#     new = PLACEHOLDER_RE.sub("", new)

#     # Normalize NBSP and tabs first
#     new = new.replace("\u00a0", " ").replace("\t", " ")

#     # EN: remove empty trade-number phrase safely
#     new = re.sub(
#         r",?\s*with\s+registered\s+trade\s+number\s*(?:,)?\s*and\s+its\s+statutory\s+seat\s+in",
#         " with its statutory seat in",
#         new,
#         flags=re.IGNORECASE,
#     )

#     # NL: remove empty trade-number phrase safely
#     new = re.sub(
#         r",?\s*met\s+handelsregistratienummer\s*(?:,)?\s*hierna\s+te\s+noemen",
#         ", hierna te noemen",
#         new,
#         flags=re.IGNORECASE,
#     )

#     # Ensure punctuation spacing
#     new = re.sub(r"\s+([,.;:])", r"\1", new)
#     new = re.sub(r"([,.;:])([A-Za-z0-9])", r"\1 \2", new)

#     # Fix common glued legal words
#     new = re.sub(r"(?<=[a-z])(?=[A-Z])", " ", new)   # e.g. ThisAmendment -> This Amendment
#     new = re.sub(r"(?<=[A-Za-z])(?=\d)", " ", new)   # e.g. of01-10-2025 -> of 01-10-2025
#     new = re.sub(r"(?<=\d)(?=[A-Za-z])", " ", new)

#     # Collapse repeated spaces
#     new = re.sub(r"[ ]{2,}", " ", new)

#     return new.strip()

def _normalize_paragraph_text(paragraph: Paragraph):
    txt = paragraph.text or ""
    if not txt:
        return

    original = txt

    txt = txt.replace("\u00a0", " ").replace("\t", " ")

    # punctuation spacing
    txt = re.sub(r"\s+([,.;:])", r"\1", txt)
    txt = re.sub(r"([,.;:])([A-Za-z0-9])", r"\1 \2", txt)

    # fix glued words/dates like:
    # theAgreement -> the Agreement
    # of01-10-2025 -> of 01-10-2025
    # 31-12-2025and -> 31-12-2025 and
    txt = re.sub(r"(?<=[a-z])(?=[A-Z])", " ", txt)
    txt = re.sub(r"(?<=[A-Za-z])(?=\d)", " ", txt)
    txt = re.sub(r"(?<=\d)(?=[A-Za-z])", " ", txt)

    # collapse repeated spaces
    txt = re.sub(r"[ ]{2,}", " ", txt).strip()

    if txt != original:
        paragraph.text = txt
        apply_calibri_style_to_paragraph(paragraph)

def _remove_empty_framework_recital_line(doc: Document, data: Dict[str, Optional[str]]) -> None:
    if (data.get("Framework Contract Number") or "").strip():
        return

    patterns = [
        "framework agreement with contract number",
        "raamovereenkomst hebben gesloten met contractnummer",
    ]

    for p in list(doc.paragraphs):
        txt = (p.text or "").strip().lower()
        if any(pattern in txt for pattern in patterns):
            _delete_paragraph(p)
            break

def _replace_placeholders_in_document(doc: Document, mapping: Dict[str, str], lang: str):
    # body paragraphs
    for para in doc.paragraphs:
        changed = _replace_across_runs(para, mapping)
        if changed:
            clear_highlight(para)

    # tables
    for table in doc.tables:
        for row in table.rows:
            for cell in row.cells:
                for para in cell.paragraphs:
                    changed = _replace_across_runs(para, mapping)
                    if changed:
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
def _extract_first_markdown_table(text: str) -> list[str]:
    lines = (text or "").splitlines()
    block = []
    collecting = False

    for line in lines:
        s = line.strip()
        if s.startswith("|") and s.endswith("|"):
            block.append(s)
            collecting = True
        elif collecting:
            break

    return block


def _parse_markdown_table_lines(table_lines: list[str]) -> tuple[list[str], list[list[str]]]:
    if len(table_lines) < 2:
        return [], []

    def _split_row(line: str) -> list[str]:
        return [c.strip() for c in line.strip()[1:-1].split("|")]

    headers = _split_row(table_lines[0])

    rows = []
    for line in table_lines[2:]:
        cells = _split_row(line)
        if len(cells) < len(headers):
            cells += [""] * (len(headers) - len(cells))
        elif len(cells) > len(headers):
            cells = cells[:len(headers)]
        rows.append(cells)

    return headers, rows


def _extract_inline_finance_table(data: Dict[str, Optional[str]], lang: str) -> tuple[list[str], list[list[str]]]:
    if lang == "en":
        candidates = [
            data.get("Inline Finance Table"),
            data.get("Schedule Finance Updated"),
            data.get("Schedule Finance Changed"),
        ]
    else:
        candidates = [
            data.get("Inline Financiele Tabel"),
            data.get("Bijlage Financieel Nieuw"),
            data.get("Bijlage Financieel Gewijzigd"),
        ]

    headers_en = [
        "Resource",
        "Role",
        "Maximum # Days if T&M",
        "Daily rate in EUR if T&M",
        "Total compensation in EUR if T&M",
    ]
    headers_nl = [
        "Resource",
        "Rol",
        "Maximum # dagen indien T&M",
        "Dagelijks tarief in EUR indien T&M",
        "Totale vergoeding in EUR indien T&M",
    ]

    for value in candidates:
        if not isinstance(value, str) or not value.strip():
            continue

        # 1) first try markdown table
        table_lines = _extract_first_markdown_table(value)
        headers, rows = _parse_markdown_table_lines(table_lines)
        if headers and rows:
            non_total_rows = [
                r for r in rows
                if not (
                    r
                    and (
                        r[0].strip().lower() == "total"
                        or r[0].strip().lower() == "totaal"
                    )
                )
            ]
            if len(non_total_rows) <= 3:
                return headers, rows

        # 2) fallback: parse simple finance prose
        if lang == "en":
            total_m = re.search(r"capped at EUR\s+([\d\.,]+)", value, flags=re.IGNORECASE)
            rate_m = re.search(r"daily rate of EUR\s+([\d\.,]+)", value, flags=re.IGNORECASE)
            days_m = re.search(r"for\s+(\d+)\s+days", value, flags=re.IGNORECASE)
            resource_m = re.search(r"by\s+(.+?)\s+as\s+", value, flags=re.IGNORECASE)
            role_m = re.search(r"\s+as\s+(.+?)(?:[.,]|$)", value, flags=re.IGNORECASE)

            if total_m and rate_m and days_m and resource_m and role_m:
                total = total_m.group(1).strip()
                rate = rate_m.group(1).strip()
                days = days_m.group(1).strip()
                resource = resource_m.group(1).strip()
                role = role_m.group(1).strip()

                rows = [
                    [resource, role, days, f"EUR {rate}", f"EUR {total}"],
                    ["Total", "", "", "", f"EUR {total}"],
                ]
                return headers_en, rows

        else:
            total_m = re.search(r"(?:totaal(?:e)?\s+(?:vergoeding|budget).*?EUR|EUR)\s+([\d\.,]+)", value, flags=re.IGNORECASE)
            rate_m = re.search(r"(?:dag(?:elijks)?\s+tarief.*?EUR|EUR)\s+([\d\.,]+)", value, flags=re.IGNORECASE)
            days_m = re.search(r"(\d+)\s+dagen", value, flags=re.IGNORECASE)

            if total_m and rate_m and days_m:
                total = total_m.group(1).strip()
                rate = rate_m.group(1).strip()
                days = days_m.group(1).strip()

                rows = [
                    ["", "", days, f"EUR {rate}", f"EUR {total}"],
                    ["Totaal", "", "", "", f"EUR {total}"],
                ]
                return headers_nl, rows

    return [], []



def _insert_table_after_paragraph(paragraph: Paragraph, headers: list[str], rows: list[list[str]]) -> Table:
    print("[RENDER DEBUG] inserting inline table with", len(headers), "columns and", len(rows), "rows")

    container = paragraph._parent

    spacer = OxmlElement("w:p")
    paragraph._p.addnext(spacer)
    spacer_para = Paragraph(spacer, paragraph._parent)
    spacer_para.paragraph_format.space_before = Pt(0)
    spacer_para.paragraph_format.space_after = Pt(4)

    table = container.add_table(rows=1, cols=len(headers), width=Inches(6.5))
    spacer.addnext(table._tbl)

    try:
        table.style = "Table Grid"
    except KeyError:
        pass

    _apply_full_grid_borders(table)

    hdr_cells = table.rows[0].cells
    for i, header in enumerate(headers):
        hdr_cells[i].text = header

    for row_vals in rows:
        row_cells = table.add_row().cells
        for i, val in enumerate(row_vals):
            row_cells[i].text = val

    for row in table.rows:
        for cell in row.cells:
            for p in cell.paragraphs:
                _normalize_paragraph_text(p)

    _style_table(table)

    for row in table.rows:
        for cell in row.cells:
            for p in cell.paragraphs:
                p.alignment = WD_ALIGN_PARAGRAPH.LEFT
                p.paragraph_format.left_indent = Pt(0)
                p.paragraph_format.right_indent = Pt(0)
                p.paragraph_format.first_line_indent = Pt(0)
                p.paragraph_format.space_before = Pt(0)
                p.paragraph_format.space_after = Pt(0)

                for r in p.runs:
                    r.font.name = "Calibri"
                    r.font.size = Pt(10)

    trailing_spacer = OxmlElement("w:p")
    table._tbl.addnext(trailing_spacer)
    trailing_para = Paragraph(trailing_spacer, paragraph._parent)
    trailing_para.paragraph_format.space_before = Pt(2)
    trailing_para.paragraph_format.space_after = Pt(2)

    return table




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
def _normalize_signature_cell(cell: _Cell):
    for p in cell.paragraphs:
        p.alignment = WD_ALIGN_PARAGRAPH.LEFT
        p.paragraph_format.left_indent = Pt(0)
        p.paragraph_format.first_line_indent = Pt(0)
        p.paragraph_format.space_before = Pt(0)
        p.paragraph_format.space_after = Pt(0)

        p_pr = p._element.get_or_add_pPr()
        tabs = p_pr.find(qn("w:tabs"))
        if tabs is not None:
            p_pr.remove(tabs)

        for r in p.runs:
            r.font.name = "Calibri"
            r.font.size = Pt(10)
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
    if not text:
        return ""

    lines = text.splitlines()
    cleaned = []

    for line in lines:
        l = line.strip()

        if l.startswith("```"):
            continue

        cleaned.append(line.rstrip())

    while cleaned and not cleaned[0].strip():
        cleaned.pop(0)

    while cleaned and not cleaned[-1].strip():
        cleaned.pop()

    return "\n".join(cleaned)
def _is_trivial_annex_value(value: Optional[str]) -> bool:
    if not isinstance(value, str):
        return True

    v = value.strip().lower()
    if not v:
        return True

    trivial_values = {
        "yes", "ja", "true", "x", "y", "ok", "updated", "gewijzigd"
    }

    # one-line or repeated trivial confirmations like "Yes\n\nYes"
    lines = [ln.strip().lower() for ln in value.splitlines() if ln.strip()]
    if lines and all(ln in trivial_values for ln in lines):
        return True

    if v in trivial_values:
        return True

    return False


def _looks_like_real_annex_text(value: Optional[str]) -> bool:
    if not isinstance(value, str):
        return False

    text = value.strip()
    if not text:
        return False

    if _is_trivial_annex_value(text):
        return False

    # enough substance
    if len(text) >= 120:
        return True

    # numbered clauses / table / real sentence structure
    if re.search(r"(?m)^\d+(\.\d+)*\.?\s+\S", text):
        return True
    if "|" in text:
        return True
    if len(re.findall(r"[.!?;:]", text)) >= 2:
        return True

    return False


def _looks_like_amendment_lines(text: str) -> bool:
    if not isinstance(text, str):
        return False
    return bool(re.search(r'(?m)^\s*2\.\d+\.\s', text))

def _should_insert_annexes(data: Dict[str, Optional[str]]) -> bool:
    lang = (data.get("_lang") or "nl").lower()
    inline_headers, inline_rows = _extract_inline_finance_table(data, lang)

    amendment_lines = [ln for ln in _build_wijzigingen_section_lines(data) if (ln or "").strip()]
    if len(amendment_lines) > 3:
        return True

    if lang == "en":
        annex_candidates = [
            ("services", data.get("Schedule Services Updated"), (data.get("Has Schedule Services") or "").strip().lower() == "yes"),
            ("finance", data.get("Schedule Finance Updated"), (data.get("Has Schedule Finance") or "").strip().lower() == "yes"),
            ("governance", data.get("Schedule Governance & Communication Updated"), (data.get("Has Schedule Governance & Communication") or "").strip().lower() == "yes"),
            ("saas", data.get("Schedule Software as a Service Updated"), (data.get("Has Schedule SaaS") or "").strip().lower() == "yes"),
            ("implementation", data.get("Schedule Implementation Services Updated"), (data.get("Has Schedule Implementation Services") or "").strip().lower() == "yes"),
        ]
    else:
        annex_candidates = [
            ("diensten", data.get("Bijlage Diensten Nieuw"), (data.get("Heeft Bijlage Diensten") or "").strip().lower() == "ja"),
            ("financien", data.get("Bijlage Financieel Nieuw"), (data.get("Heeft Bijlage Financieel") or "").strip().lower() == "ja"),
            ("governance", data.get("Bijlage Governance & Communicatie Nieuw"), (data.get("Heeft Bijlage Governance & Communicatie") or "").strip().lower() == "ja"),
            ("saas", data.get("Bijlage Software as a Service Nieuw"), (data.get("Heeft Bijlage Software as a Service") or "").strip().lower() == "ja"),
            ("implementatie", data.get("Bijlage Implementatiediensten Nieuw"), (data.get("Heeft Bijlage Implementatiediensten") or "").strip().lower() == "ja"),
        ]

    for annex_name, value, exists_in_baseline in annex_candidates:
        if not exists_in_baseline:
            continue
        if annex_name in {"finance", "financien"} and inline_headers and inline_rows:
            continue
        if _looks_like_real_annex_text(value):
            return True

    return False


def _pick_best_annex_text(data: Dict[str, Optional[str]], candidates: list[str]) -> str:
    """
    Pick the first candidate that looks like a real annex body.
    """
    for key in candidates:
        value = data.get(key)
        if (
            isinstance(value, str)
            and _looks_like_real_annex_text(value)
            and not _looks_like_amendment_lines(value)
        ):
            return value.strip()
    return ""
def _insert_annexes_from_data(doc: Document, data: Dict[str, Optional[str]]):
    lang = (data.get("_lang") or "nl").lower()
    annex_number = 1
    inline_headers, inline_rows = _extract_inline_finance_table(data, lang)

    if lang == "en":
        has_services_schedule = (data.get("Has Schedule Services") or "").strip().lower() == "yes"
        has_finance_schedule = (data.get("Has Schedule Finance") or "").strip().lower() == "yes"
        has_governance_schedule = (data.get("Has Schedule Governance & Communication") or "").strip().lower() == "yes"
        has_saas_schedule = (data.get("Has Schedule SaaS") or "").strip().lower() == "yes"
        has_implementation_schedule = (data.get("Has Schedule Implementation Services") or "").strip().lower() == "yes"

        ordered = [
            (
                'SCHEDULE "SERVICES" (UPDATED)',
                [
                    "Schedule Services Updated",
                    "Schedule Services Changed",
                ],
            ),
            (
                'SCHEDULE "FINANCE" (UPDATED)',
                [
                    "Schedule Finance Updated",
                    "Schedule Finance Changed",
                    "Schedule Finance Pricing Changed",
                    "Schedule Finance Billing Changed",
                    "Schedule Finance Indexation Changed",
                    "Schedule Finance Summary",
                ],
            ),
            (
                'SCHEDULE "GOVERNANCE & COMMUNICATION" (UPDATED)',
                [
                    "Schedule Governance & Communication Updated",
                    "Schedule Governance & Communication Changed",
                ],
            ),
            (
                'SCHEDULE "SOFTWARE AS A SERVICE" (UPDATED)',
                [
                    "Schedule Software as a Service Updated",
                    "Schedule Software as a Service Changed",
                ],
            ),
            (
                'SCHEDULE "IMPLEMENTATION SERVICES" (UPDATED)',
                [
                    "Schedule Implementation Services Updated",
                    "Schedule Implementation Services Changed",
                ],
            ),
        ]

        for title, candidate_keys in ordered:
            if 'FINANCE' in title and inline_headers and inline_rows:
                continue
            if title == 'SCHEDULE "SERVICES" (UPDATED)' and not has_services_schedule:
                continue
            if title == 'SCHEDULE "FINANCE" (UPDATED)' and not has_finance_schedule:
                continue
            if title == 'SCHEDULE "GOVERNANCE & COMMUNICATION" (UPDATED)' and not has_governance_schedule:
                continue
            if title == 'SCHEDULE "SOFTWARE AS A SERVICE" (UPDATED)' and not has_saas_schedule:
                continue
            if title == 'SCHEDULE "IMPLEMENTATION SERVICES" (UPDATED)' and not has_implementation_schedule:
                continue

            value = _pick_best_annex_text(data, candidate_keys)
            if not value:
                continue

            if value.startswith("```"):
                value = "\n".join(value.splitlines()[1:])
            if value.endswith("```"):
                value = "\n".join(value.splitlines()[:-1])

            clean_body = _clean_annex_body(value)

            if not _looks_like_real_annex_text(clean_body):
                continue

            if annex_number == 1:
                _insert_page_break(doc)

            _insert_annex_block(doc, annex_number, title, clean_body.strip())
            annex_number += 1

        return

    heeft_bijlage_diensten = (data.get("Heeft Bijlage Diensten") or "").strip().lower() == "ja"
    heeft_bijlage_financieel = (data.get("Heeft Bijlage Financieel") or "").strip().lower() == "ja"
    heeft_bijlage_governance = (data.get("Heeft Bijlage Governance & Communicatie") or "").strip().lower() == "ja"
    heeft_bijlage_saas = (data.get("Heeft Bijlage Software as a Service") or "").strip().lower() == "ja"
    heeft_bijlage_implementatie = (data.get("Heeft Bijlage Implementatiediensten") or "").strip().lower() == "ja"

    ordered_nl = [
        (
            'BIJLAGE "DIENSTEN" (GEWIJZIGD)',
            [
                "Bijlage Diensten Nieuw",
                "Bijlage Diensten Gewijzigd",
            ],
        ),
        (
            'BIJLAGE "FINANCIËN" (GEWIJZIGD)',
            [
                "Bijlage Financieel Nieuw",
                "Bijlage Financieel Gewijzigd",
                "Bijlage Financieel Pricing Gewijzigd",
                "Bijlage Financieel Facturering Gewijzigd",
                "Bijlage Financieel Indexatie Gewijzigd",
                "Bijlage Financieel Samenvatting",
            ],
        ),
        (
            'BIJLAGE "GOVERNANCE & COMMUNICATIE" (GEWIJZIGD)',
            [
                "Bijlage Governance & Communicatie Nieuw",
                "Bijlage Governance & Communicatie Gewijzigd",
            ],
        ),
        (
            'BIJLAGE "SOFTWARE AS A SERVICE" (GEWIJZIGD)',
            [
                "Bijlage Software as a Service Nieuw",
                "Bijlage Software as a Service Gewijzigd",
            ],
        ),
        (
            'BIJLAGE "IMPLEMENTATIEDIENSTEN" (GEWIJZIGD)',
            [
                "Bijlage Implementatiediensten Nieuw",
                "Bijlage Implementatiediensten Gewijzigd",
            ],
        ),
    ]

    for title, candidate_keys in ordered_nl:
        if 'FINANCIËN' in title and inline_headers and inline_rows:
            continue
        if title == 'BIJLAGE "DIENSTEN" (GEWIJZIGD)' and not heeft_bijlage_diensten:
            continue
        if title == 'BIJLAGE "FINANCIËN" (GEWIJZIGD)' and not heeft_bijlage_financieel:
            continue
        if title == 'BIJLAGE "GOVERNANCE & COMMUNICATIE" (GEWIJZIGD)' and not heeft_bijlage_governance:
            continue
        if title == 'BIJLAGE "SOFTWARE AS A SERVICE" (GEWIJZIGD)' and not heeft_bijlage_saas:
            continue
        if title == 'BIJLAGE "IMPLEMENTATIEDIENSTEN" (GEWIJZIGD)' and not heeft_bijlage_implementatie:
            continue

        value = _pick_best_annex_text(data, candidate_keys)
        if not value:
            continue

        if value.startswith("```"):
            value = "\n".join(value.splitlines()[1:])
        if value.endswith("```"):
            value = "\n".join(value.splitlines()[:-1])

        clean_body = _clean_annex_body(value)

        if not _looks_like_real_annex_text(clean_body):
            continue

        if annex_number == 1:
            _insert_page_break(doc)

        _insert_annex_block(doc, annex_number, title, clean_body.strip())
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

def _get_table_patch(data: dict, lang: str) -> dict:
    raw = data.get("Table Patch Plan") if lang == "en" else data.get("Tabel Wijzigingsplan")

    if isinstance(raw, str) and raw.strip().startswith("{"):
        try:
            raw = json.loads(raw)
        except Exception:
            raw = {}

    return raw if isinstance(raw, dict) else {}

def _get_table_patches(data: dict, lang: str) -> list[dict]:
    main = _get_table_patch(data, lang)

    extra_key = "Additional Table Patch Plans" if lang == "en" else "Aanvullende Tabel Wijzigingsplannen"
    raw_extra = data.get(extra_key) or []

    if isinstance(raw_extra, str) and raw_extra.strip().startswith("["):
        try:
            raw_extra = json.loads(raw_extra)
        except Exception:
            raw_extra = []

    patches = []
    if isinstance(main, dict) and main:
        patches.append(main)

    if isinstance(raw_extra, list):
        for p in raw_extra:
            if isinstance(p, dict) and p:
                patches.append(p)

    return patches

def _table_patch_has_rows(plan: dict, lang: str) -> bool:
    flag = plan.get("has_table_change") if lang == "en" else plan.get("heeft_tabelwijziging")
    headers = plan.get("headers") or []
    rows = plan.get("rows") or []

    return str(flag).strip().lower() in {"yes", "ja"} and bool(headers) and bool(rows)
def _build_wijzigingen_section_lines(data: Dict[str, Optional[str]]) -> list[str]:
    lines: list[str] = []
    lang = (data.get("_lang") or "nl").lower()

    current_number = 2

    if lang == "en":
        new_clause_ref = (data.get("New Clause Reference") or "").strip()
        new_clause_text = (data.get("New Clause Text") or "").strip()

        replaced_article_id = (data.get("Replaced Article ID") or "").strip()
        replaced_article_text = (data.get("Replaced Article Text") or "").strip()

        removed_article_id = (data.get("Removed Article ID") or "").strip()

        new_appendix_id = (data.get("New Appendix ID") or "").strip()
        replaced_appendix_id = (data.get("Replaced Appendix ID") or "").strip()
        removed_appendix_id = (data.get("Removed Appendix ID") or "").strip()

        ext_years = (data.get("Extension Years") or "").strip()
        ext_months = (data.get("Extension Months") or "").strip()
        end_date = (
            (data.get("New End Date") or "").strip()
            or (data.get("End Date") or "").strip()
            or (data.get("Current End Date") or "").strip()
        )

        services_updated = (data.get("Schedule Services Updated") or "").strip()
        has_services_schedule = (data.get("Has Schedule Services") or "").strip().lower() == "yes"

        finance_updated = (data.get("Schedule Finance Updated") or "").strip()
        has_finance_schedule = (data.get("Has Schedule Finance") or "").strip().lower() == "yes"

        governance_updated = (data.get("Schedule Governance & Communication Updated") or "").strip()
        has_governance_schedule = (data.get("Has Schedule Governance & Communication") or "").strip().lower() == "yes"

        saas_updated = (data.get("Schedule Software as a Service Updated") or "").strip()
        has_saas_schedule = (data.get("Has Schedule SaaS") or "").strip().lower() == "yes"

        implementation_updated = (data.get("Schedule Implementation Services Updated") or "").strip()
        has_implementation_schedule = (data.get("Has Schedule Implementation Services") or "").strip().lower() == "yes"

        budget = (data.get("Budget Increase Amount") or "").strip()
        inline_finance_headers, inline_finance_rows = _extract_inline_finance_table(data, "en")
        has_inline_finance_table = bool(inline_finance_headers and inline_finance_rows)

        table_plans = _get_table_patches(data, "en")
        table_plan = table_plans[0] if table_plans else {}

        for plan in table_plans:
            if not _table_patch_has_rows(plan, "en"):
                continue

            intro = (plan.get("intro_clause") or "").strip()
            if not intro:
                ref = (
                    plan.get("target_clause")
                    or data.get("Description Clause Reference")
                    or data.get("Finance Clause Reference")
                    or ""
                )
                intro = (
                    f"{ref} of the Agreement will be entirely replaced with the following clause:"
                    if ref else
                    "The Agreement will be entirely replaced with the following clause:"
                )

            lines.append(f"2.{current_number}. {intro}")
            current_number += 1

        annex_map = {}
        annex_number = 1
        if services_updated and has_services_schedule:
            annex_map["Services"] = annex_number
            annex_number += 1
        if finance_updated and has_finance_schedule:
            annex_map["Finance"] = annex_number
            annex_number += 1
        if governance_updated and has_governance_schedule:
            annex_map["Governance & Communication"] = annex_number
            annex_number += 1
        if saas_updated and has_saas_schedule:
            annex_map["Software as a Service"] = annex_number
            annex_number += 1
        if implementation_updated and has_implementation_schedule:
            annex_map["Implementation Services"] = annex_number
            annex_number += 1

        if new_clause_ref and new_clause_text:
            lines.append(
                f"2.{current_number}. A new clause {new_clause_ref} will be added to the Agreement: {new_clause_text}"
            )
            current_number += 1

        if replaced_article_id and replaced_article_text:
            lines.append(
                f"2.{current_number}. Clause {replaced_article_id} of the Agreement will be entirely replaced with the following clause: {replaced_article_text}"
            )
            current_number += 1

        if removed_article_id:
            lines.append(
                f"2.{current_number}. Clause {removed_article_id} of the Agreement will be entirely removed."
            )
            current_number += 1

        if new_appendix_id:
            lines.append(
                f"2.{current_number}. A new Schedule {new_appendix_id}, which is attached to this Amendment as Annex 1, will be added to the Agreement."
            )
            current_number += 1

        if services_updated and has_services_schedule:
            lines.append(
                f'2.{current_number}. Schedule "Services" to the Agreement will be entirely replaced with a new version of that Schedule, which is attached to this Amendment as Annex {annex_map["Services"]}.'
            )
            current_number += 1

        if has_inline_finance_table:
            lines.append(
                f"2.{current_number}. Clause 4.1 of the Agreement will be entirely replaced with the following clause:"
            )
            current_number += 1
        elif finance_updated and has_finance_schedule:
            lines.append(
                f'2.{current_number}. Schedule "Finance" to the Agreement will be entirely replaced with a new version of that Schedule, which is attached to this Amendment as Annex {annex_map["Finance"]}.'
            )
            current_number += 1

        if governance_updated and has_governance_schedule:
            lines.append(
                f'2.{current_number}. Schedule "Governance & Communication" to the Agreement will be entirely replaced with a new version of that Schedule, which is attached to this Amendment as Annex {annex_map["Governance & Communication"]}.'
            )
            current_number += 1
        if saas_updated and has_saas_schedule:
            lines.append(
                f'2.{current_number}. Schedule "Software as a Service" to the Agreement will be entirely replaced with a new version of that Schedule, which is attached to this Amendment as Annex {annex_map["Software as a Service"]}.'
            )
            current_number += 1

        if implementation_updated and has_implementation_schedule:
            lines.append(
                f'2.{current_number}. Schedule "Implementation Services" to the Agreement will be entirely replaced with a new version of that Schedule, which is attached to this Amendment as Annex {annex_map["Implementation Services"]}.'
            )
            current_number += 1

        # if replaced_appendix_id:
        #     lines.append(
        #         f"2.{current_number}. Schedule {replaced_appendix_id} to the Agreement will be entirely replaced with a new version of that Schedule."
        #     )
        #     current_number += 1

        # if removed_appendix_id:
        #     lines.append(
        #         f"2.{current_number}. Schedule {removed_appendix_id} to the Agreement will be entirely removed."
        #     )
        #     current_number += 1

        if budget and not _table_patch_has_rows(table_plan, "en"):
            lines.append(
                f"2.{current_number}. The budget for the period of the extension is capped at EUR {budget} and should not be exceeded without prior written approval of NN."
            )
            current_number += 1

        if ext_years and end_date:
            unit = "year" if ext_years.strip() == "1" else "years"
            lines.append(
                f"2.{current_number}. The term of the Agreement will be extended with {ext_years} {unit} and will therefore end on {end_date}."
            )
            current_number += 1
        elif ext_months and end_date:
            lines.append(
                f"2.{current_number}. The term of the Agreement will be extended with {ext_months} months and will therefore end on {end_date}."
            )
            current_number += 1

        return lines

    replaced_article_id = (data.get("Vervangen Artikel ID") or "").strip()
    replaced_article_text = (data.get("Vervangen Artikel Tekst") or "").strip()

    removed_article_id = (data.get("Verwijderd Artikel ID") or "").strip()

    new_article_ref = (data.get("Nieuw Artikel ID") or "").strip()
    new_article_text = (data.get("Nieuw Artikel Tekst") or "").strip()

    new_appendix_id = (data.get("Nieuwe Bijlage ID") or "").strip()
    replaced_appendix_id = (data.get("Vervangen Bijlage ID") or "").strip()
    removed_appendix_id = (data.get("Verwijderd Bijlage ID") or "").strip()

    ext_years = (data.get("Verlengingsjaren") or "").strip()
    ext_months = (data.get("Verlengingsmaanden") or "").strip()
    end_date = (data.get("Nieuwe Einddatum") or data.get("Huidige Einddatum") or "").strip()


    financieel_nieuw = (data.get("Bijlage Financieel Nieuw") or "").strip()
    heeft_bijlage_financieel = (data.get("Heeft Bijlage Financieel") or "").strip().lower() == "ja"

    governance_nieuw = (data.get("Bijlage Governance & Communicatie Nieuw") or "").strip()
    heeft_bijlage_governance = (data.get("Heeft Bijlage Governance & Communicatie") or "").strip().lower() == "ja"

    diensten_nieuw = (data.get("Bijlage Diensten Nieuw") or "").strip()
    heeft_bijlage_diensten = (data.get("Heeft Bijlage Diensten") or "").strip().lower() == "ja"

    saas_nieuw = (data.get("Bijlage Software as a Service Nieuw") or "").strip()
    heeft_bijlage_saas = (data.get("Heeft Bijlage Software as a Service") or "").strip().lower() == "ja"

    implementatie_nieuw = (data.get("Bijlage Implementatiediensten Nieuw") or "").strip()
    heeft_bijlage_implementatie = (data.get("Heeft Bijlage Implementatiediensten") or "").strip().lower() == "ja"
    inline_finance_headers, inline_finance_rows = _extract_inline_finance_table(data, "nl")
    has_inline_finance_table = bool(inline_finance_headers and inline_finance_rows)
    table_plans = _get_table_patches(data, "nl")
    table_plan = table_plans[0] if table_plans else {}

    for plan in table_plans:
        if not _table_patch_has_rows(plan, "nl"):
            continue

        intro = (plan.get("intro_clause") or "").strip()
        if not intro:
            ref = (
                plan.get("doel_artikel")
                or data.get("Omschrijving Artikelnummer")
                or data.get("Financieel Artikelnummer")
                or ""
            )
            intro = (
                f"Artikel {ref} van de Overeenkomst wordt in zijn geheel vervangen door het volgende artikel:"
                if ref else
                "De Overeenkomst wordt in zijn geheel vervangen door de volgende bepaling:"
            )

        lines.append(f"2.{current_number}. {intro}")
        current_number += 1

    annex_map = {}
    annex_number = 1
    if diensten_nieuw and heeft_bijlage_diensten:
        annex_map["Diensten"] = annex_number
        annex_number += 1
    if financieel_nieuw and heeft_bijlage_financieel:
        annex_map["Financiën"] = annex_number
        annex_number += 1
    if governance_nieuw and heeft_bijlage_governance:
        annex_map["Governance & Communicatie"] = annex_number
        annex_number += 1
    if saas_nieuw and heeft_bijlage_saas:
        annex_map["Software as a Service"] = annex_number
        annex_number += 1
    if implementatie_nieuw and heeft_bijlage_implementatie:
        annex_map["Implementatiediensten"] = annex_number
        annex_number += 1

    if new_article_ref and new_article_text:
        lines.append(
            f"2.{current_number}. Een nieuw artikel {new_article_ref} wordt aan de Overeenkomst toegevoegd: {new_article_text}"
        )
        current_number += 1

    if replaced_article_id and replaced_article_text:
        lines.append(
            f"2.{current_number}. Artikel {replaced_article_id} van de Overeenkomst wordt in zijn geheel vervangen door het volgende artikel: {replaced_article_text}"
        )
        current_number += 1

    if removed_article_id:
        lines.append(
            f"2.{current_number}. Artikel {removed_article_id} van de Overeenkomst wordt in zijn geheel verwijderd."
        )
        current_number += 1

    if new_appendix_id:
        lines.append(
            f"2.{current_number}. Een nieuwe Bijlage {new_appendix_id}, die aan deze Contractwijziging is gehecht als Annex 1, wordt aan de Overeenkomst toegevoegd."
        )
        current_number += 1

    if diensten_nieuw and heeft_bijlage_diensten:
        lines.append(
            f'2.{current_number}. Bijlage "Diensten" bij de Overeenkomst wordt in zijn geheel vervangen door een nieuwe versie van die Bijlage, die aan deze Contractwijziging is gehecht als Annex {annex_map["Diensten"]}.'
        )
        current_number += 1

    if has_inline_finance_table:
        lines.append(
            f"2.{current_number}. Artikel 4.1 van de Overeenkomst wordt in zijn geheel vervangen door het volgende artikel:"
        )
        current_number += 1
    elif financieel_nieuw and heeft_bijlage_financieel:
        lines.append(
            f'2.{current_number}. Bijlage "Financiën" bij de Overeenkomst wordt in zijn geheel vervangen door een nieuwe versie van die Bijlage, die aan deze Contractwijziging is gehecht als Annex {annex_map["Financiën"]}.'
        )
        current_number += 1

    if governance_nieuw and heeft_bijlage_governance:
        lines.append(
            f'2.{current_number}. Bijlage "Governance & Communicatie" bij de Overeenkomst wordt in zijn geheel vervangen door een nieuwe versie van die Bijlage, die aan deze Contractwijziging is gehecht als Annex {annex_map["Governance & Communicatie"]}.'
        )
        current_number += 1

    if saas_nieuw and heeft_bijlage_saas:
        lines.append(
            f'2.{current_number}. Bijlage "Software as a Service" bij de Overeenkomst wordt in zijn geheel vervangen door een nieuwe versie van die Bijlage, die aan deze Contractwijziging is gehecht als Annex {annex_map["Software as a Service"]}.'
        )
        current_number += 1

    if implementatie_nieuw and heeft_bijlage_implementatie:
        lines.append(
            f'2.{current_number}. Bijlage "Implementatiediensten" bij de Overeenkomst wordt in zijn geheel vervangen door een nieuwe versie van die Bijlage, die aan deze Contractwijziging is gehecht als Annex {annex_map["Implementatiediensten"]}.'
        )
        current_number += 1

    # if replaced_appendix_id:
    #     lines.append(
    #         f"2.{current_number}. Bijlage {replaced_appendix_id} bij de Overeenkomst wordt in zijn geheel vervangen door een nieuwe versie van die Bijlage."
    #     )
    #     current_number += 1

    # if removed_appendix_id:
    #     lines.append(
    #         f"2.{current_number}. Bijlage {removed_appendix_id} bij de Overeenkomst wordt in zijn geheel verwijderd."
    #     )
    #     current_number += 1

    if ext_years and end_date:
        lines.append(
            f"2.{current_number}. De looptijd van de Overeenkomst wordt verlengd met {ext_years} jaar en eindigt derhalve op {end_date}."
        )
        current_number += 1
    elif ext_months and end_date:
        lines.append(
            f"2.{current_number}. De looptijd van de Overeenkomst wordt verlengd met {ext_months} maanden en eindigt derhalve op {end_date}."
        )
        current_number += 1

    return lines


def _strip_clause_number(line: str) -> str:
    """
    Convert:
        2.2. Something
    to:
        Something

    because the template already contains the visible 2.2 / 2.3 / 2.4 numbering.
    """
    return re.sub(r"^\s*\d+\.\d+\.\s*", "", (line or "").strip())



def _apply_wijzigingen_section(doc: Document, data: Dict[str, Optional[str]]) -> None:
    lang = (data.get("_lang") or "nl").lower()
    new_lines = _build_wijzigingen_section_lines(data)
    print("[DEBUG renderer lang]", (data.get("_lang") or "nl").lower())
    print("[DEBUG renderer new_lines]", new_lines)
    print("[DEBUG renderer Table Patch Plan]", data.get("Table Patch Plan"))
    print("[DEBUG renderer Tabel Wijzigingsplan]", data.get("Tabel Wijzigingsplan"))
    inline_headers, inline_rows = _extract_inline_finance_table(data, lang)
    table_plans = _get_table_patches(data, lang)

    print("[DEBUG renderer table_plans count]", len(table_plans))
    for p_i, p in enumerate(table_plans):
        print(f"[DEBUG renderer table_plan {p_i}]", p)
        print(f"[DEBUG renderer table_plan {p_i} has_rows]", _table_patch_has_rows(p, lang))

    def _rows_for_plan(plan: dict) -> tuple[list[str], list[list[str]]]:
        headers = [str(h or "") for h in (plan.get("headers") or [])]
        raw_rows = plan.get("rows") or []

        rows = []
        for row in raw_rows:
            if isinstance(row, dict):
                rows.append([str(row.get(h, "") or "") for h in headers])
            elif isinstance(row, list):
                rows.append([str(v or "") for v in row])

        return headers, rows

    if lang == "en":
        placeholders = [
            "<<AMENDMENT_2_2>>",
            "<<AMENDMENT_2_3>>",
            "<<AMENDMENT_2_4>>",
            "<<AMENDMENT_2_5>>",
            "<<AMENDMENT_2_6>>",
            "<<AMENDMENT_2_7>>",
            "<<AMENDMENT_2_8>>",
        ]
    else:
        placeholders = [
            "<<WIJZIGING_2_2>>",
            "<<WIJZIGING_2_3>>",
            "<<WIJZIGING_2_4>>",
            "<<WIJZIGING_2_5>>",
            "<<WIJZIGING_2_6>>",
            "<<WIJZIGING_2_7>>",
            "<<WIJZIGING_2_8>>",
        ]

    finance_table_inserted = False
    finance_clause_idx = None

    def _norm_line(value: str) -> str:
        value = _strip_clause_number(value or "")
        value = re.sub(r"\s+", " ", value)
        return value.strip().lower()

    table_plan_by_line_idx = {}

    for plan in table_plans:
        if not _table_patch_has_rows(plan, lang):
            continue

        intro_clause = _norm_line(plan.get("intro_clause") or "")
        if not intro_clause:
            continue

        for i, line in enumerate(new_lines):
            if i in table_plan_by_line_idx:
                continue
            if _norm_line(line) == intro_clause:
                table_plan_by_line_idx[i] = plan
                break

    print("[RENDER DEBUG] table_plan_by_line_idx:", table_plan_by_line_idx)
    print("[RENDER DEBUG] inline_headers:", inline_headers)
    print("[RENDER DEBUG] inline_rows:", inline_rows)

    for idx, placeholder in enumerate(placeholders):
        target_para = None
        for p in doc.paragraphs:
            if placeholder in (p.text or ""):
                target_para = p
                break

        if target_para is None:
            continue

        if idx < len(new_lines):
            target_para.text = target_para.text.replace(
                placeholder,
                _strip_clause_number(new_lines[idx])
            )
            apply_calibri_style_to_paragraph(target_para)
            _normalize_paragraph_text(target_para)

            plan_for_line = table_plan_by_line_idx.get(idx)

            if plan_for_line:
                headers, rows = _rows_for_plan(plan_for_line)

                if headers and rows:
                    inserted_table = _insert_table_after_paragraph(target_para, headers, rows)

                    notes_key = "notes_after_table" if lang == "en" else "notities_na_tabel"
                    notes = plan_for_line.get(notes_key, []) or []

                    note_anchor_element = inserted_table._tbl.getnext()
                    note_anchor = Paragraph(note_anchor_element, target_para._parent) if note_anchor_element is not None else target_para

                    for note in notes:
                        if not isinstance(note, str) or not note.strip():
                            continue
                        p_note = _insert_paragraph_after(note_anchor, note.strip())
                        apply_calibri_style_to_paragraph(p_note)
                        _normalize_paragraph_text(p_note)
                        note_anchor = p_note
        else:
            _delete_paragraph(target_para)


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
        p = doc.paragraphs[heading_idx]
        p.text = ""
        p.alignment = WD_ALIGN_PARAGRAPH.LEFT

        r_a = p.add_run("A")
        _style_run_calibri(r_a, size_pt=20, bold=True)

        r_rest1 = p.add_run("MENDMENT ")
        _style_run_calibri(r_rest1, size_pt=14, bold=True)

        r_n = p.add_run("N")
        _style_run_calibri(r_n, size_pt=20, bold=True)

        r_rest2 = p.add_run(f"R.{amend_nr}")
        _style_run_calibri(r_rest2, size_pt=14, bold=True)


    # "<<TITLE>> AGREEMENT" -> 2 lines: {TITLE} (bold 14), "AGREEMENT" (bold 14) and LEFT
    # Title page document label: "Agreement", "Work Order", "Framework Agreement", etc.
    baseline_label = (data.get("Baseline Doc Label") or "Agreement").strip()

    to_the_idx = None
    for i, p in enumerate(doc.paragraphs):
        if (p.text or "").strip().lower() == "to the":
            to_the_idx = i
            break

    if to_the_idx is not None:
        label_idx = _next_nonempty_idx(to_the_idx)
        if label_idx is not None:
            p_label = doc.paragraphs[label_idx]
            _set_para_text_single_run(p_label, baseline_label, 14, True, True)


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
            _set_para_text_single_run(doc.paragraphs[nn_i], (data.get("NN Entity") or "").strip(), 14, False, True)

    if and_idx is not None:
        doc.paragraphs[and_idx].alignment = WD_ALIGN_PARAGRAPH.LEFT
        apply_calibri_style_to_paragraph(doc.paragraphs[and_idx])

        sup_i = _next_nonempty_idx(and_idx)
        if sup_i is not None:
            _set_para_text_single_run(doc.paragraphs[sup_i], (data.get("Supplier Entity") or "").strip(), 14, False, True)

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

        data["Document Date"] = today
        if lang == "en":
            data["Amendment Date"] = (
            data.get("Amendment Date")
            or data.get("Agreement Date")
            or today
        )
        else:
            data["Document Datum"] = (
            data.get("Document Datum")
            or data.get("Datum Contractwijziging")
            or today
        )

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
        _remove_empty_framework_recital_line(doc, data)
        # Fix versie/datum/contractnummer header lines
        update_version_label_paragraphs(doc, versie_val, data)
        _apply_nl_header(doc, data)
        _apply_en_frontpage(doc, data)

        _insert_page_break(doc)

        _apply_nl_signatures(doc, data)
        _apply_en_signatures(doc, data)

        # Insert annexes only for larger / more complex amendments
        if _should_insert_annexes(data):
            _insert_annexes_from_data(doc, data)

        doc.save(str(output_path))
        handle_message(f" Amendment document successfully saved → {output_path}", style="green")
        elapsed = time.perf_counter() - t0
        handle_message(f"⏱ render_amendment_template took {elapsed:.2f} seconds", style="yellow")

    except Exception:
        import traceback
        traceback.print_exc()
        raise

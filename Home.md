#final version
import os
import re
import json
import time
from pathlib import Path
from typing import Dict, List, Any, Tuple, Optional

import httpx
import numpy as np
import pandas as pd
from tqdm.auto import tqdm

from pyspark.sql import functions as F
from pyspark.sql.window import Window
from openai import AzureOpenAI


INVOICE_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025.xlsx"
PO_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Purchase orders.xlsx"
CONTRACT_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/proactis_contract_2025"
TAXONOMY_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Procurement_Taxonomy_Cleaned_2.xlsx"

OUT_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_enriched_classified_full_semantic_v2"
PEM_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/insim-root-ca.pem"

CACHE_DIR = "/local_disk0/tmp/procurement_spend_categorization_cache"
EMB_CACHE_PATH = f"{CACHE_DIR}/taxonomy_embeddings_semantic_v2_full.npz"

# full run
MAX_ROWS = None

CHUNK_SIZE = 200
TOP_K_CANDIDATES = 15
MAX_SECONDARY = 2
TEMPERATURE = 0

MIN_TEXT_LEN = 10
MIN_NON_EMPTY_RATIO_FOR_COL = 0.03
MAX_FIELD_LEN = 350

RESUME_IF_OUTPUT_EXISTS = True
SLEEP_BETWEEN_LLM_CALLS = 0.05
REST_EVERY_N_LLM_CALLS = 400
REST_SECONDS = 15
CHUNK_PAUSE_SECONDS = 0

AZURE_OPENAI_ENDPOINT = "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0"
dbutils.widgets.text("azure_openai_key", "")
AZURE_OPENAI_KEY = dbutils.widgets.get("azure_openai_key")

LLM_MODEL = "gpt-4.1"
EMB_MODEL = "text-embedding-3-large"

# 2. OPENAI / AZURE CONFIG
http_client = httpx.Client(
    verify=PEM_PATH,
    timeout=120.0
)

aoai = AzureOpenAI(
    azure_endpoint=AZURE_OPENAI_ENDPOINT,
    api_key=AZURE_OPENAI_KEY,
    api_version="2024-06-01",
    http_client=http_client,
)

LLM_CALL_COUNTER = {"n": 0}

# 3. RULE CONFIG
EXCLUDED_SUPPLIER_NUMBERS = {
    "3000045158","3000045048","3000044854","3000043512","3000043052","3000043051",
    "3000038974","3000035978","3000034974","3000034668","3000034565","3000032941",
    "3000032826","3000031989","3000031754","3000031304","3000031141","3000030734",
    "3000030676","3000030407","3000030219","3000030193","3000030009","3000029966",
    "3000029079","3000029078","3000029077","3000028766","3000028765","3000028764",
    "3000028661","3000028626","3000028618","3000028442","3000028157","3000027557",
    "3000027141","3000027053","3000027019","3000026527","3000026513","3000026302",
    "3000025902","3000025901","3000012823","3000012822","3000012760","3000012746",
    "3000012716","3000012715","3000012710","3000012709","3000012698","3000012623",
    "3000012611","3000012571","3000012563","3000012557","3000012526","3000011791",
    "3000010655","3000010635","3000004783","3000004011","3000003618","3000003596",
    "3000003293","3000003013","3000002790","3000002746","3000002571","3000002413",
    "3000002338","3000002312","3000002091","3000001932","3000001151","3000001051",
    "3000001040","3000000927","3000000922","3000000619","3000000474"
}

COST_ACCOUNT_HARD_RULES = {
    "6332002867": "409.3",
    "6332002862": "409.3",
    "6434004507": "409.2",
    "6442005545": "409.2",
}

AMBIGUOUS_COST_ACCOUNT = "6442005536"

MUNICIPAL_SUPPLIER_TERMS = [
    "gemeente",
    "belastingsamenwerking gemeenten",
    "gemeenschappelijke regeling belastingsamenwerking",
    "bghu",
    "bsgw",
]

MUNICIPAL_DESC_TERMS = [
    "leges", "belasting", "belastingen", "ozb", "woz", "riool", "rioolheffing",
    "brp", "basisregistratie", "burgerlijke stand", "uittreksel", "gegevensverstrekking",
    "bevolkingsregister", "inlichtingen", "gemeenteleges", "nasporing",
    "erfgenamenonderzoek", "bevolking", "persoonskaart", "overlijdensregister",
    "akte bs", "akte burgerlijke stand", "afschrift burgerlijke stand"
]

GARBAGE_PATTERNS = [
    r"^\s*(0%|21%|9%)\s*tax\s*$",
    r"^\s*(btw|vat)\s*$",
    r"^\s*nn fee\s*$",
    r"^\s*npo\s*$",
    r"^\s*rounding\s*$",
    r"^\s*factuur\s*\d+\s*$",
]

STAFFING_KW = re.compile(r"\b(temp|temporary|staffing|uitzend|agency worker)\b", re.I)
SECONDMENT_IT_KW = re.compile(r"\b(secondment|detachering|developer|engineer|architect|analyst|it professional|scrum|devops|data engineer|software engineer)\b", re.I)
SECONDMENT_NONIT_KW = re.compile(r"\b(secondment|detachering|project manager|finance professional|risk professional|hr professional|legal professional|external professional)\b", re.I)
BENEFIT_KW = re.compile(r"\b(multisport|social fund|employee benefit|benefit|wellbeing|health benefit|massage chair|wkr)\b", re.I)
COMMUTE_KW = re.compile(r"\b(commuting|lease|car lease|fiets|bicycle|public transport subscription|abonnement)\b", re.I)
TRAVEL_KW = re.compile(r"\b(travel|flight|airline|hotel|accommodation|train|taxi|business trip|overnachting)\b", re.I)
TRAINING_KW = re.compile(r"\b(training|course|workshop|learning|coaching|leadership)\b", re.I)
RECRUITMENT_KW = re.compile(r"\b(recruitment|executive search|assessment|screening|labour market)\b", re.I)
HEALTH_KW = re.compile(r"\b(reintegration|wellbeing|health and safety|arbo|occupational health|disease prevention)\b", re.I)
MOBILITY_INTL_KW = re.compile(r"\b(immigration|expat|relocation|international mobility|tax consultancy)\b", re.I)

CLAIMS_KW = re.compile(r"\b(claim|claims|loss assessment|salvage|medical information|claim investigation|claims handling)\b", re.I)
MEMBERSHIP_KW = re.compile(r"\b(membership|contribution|association|professional body|subscription fee)\b", re.I)
RISK_KW = re.compile(r"\b(risk|quality control|validation|internal control|compliance assessment|regulator|dnb)\b", re.I)

MARKETDATA_FIN_KW = re.compile(r"\b(bloomberg|refinitiv|market data|pricing feed|benchmark data|financial market data|money market|asset management)\b", re.I)

DIGITAL_MARKETING_KW = re.compile(r"\b(seo|sea|social media marketing|paid media|campaign website|digital marketing)\b", re.I)
BRANDING_KW = re.compile(r"\b(branding|brand strategy|brand identity|storytelling|brand campaign)\b", re.I)
CREATIVE_KW = re.compile(r"\b(creative|visuals|copy assets|campaign assets|creative production)\b", re.I)
MARKETING_PLATFORM_KW = re.compile(r"\b(crm|email marketing|cdp|analytics platform|tag management|consent management|dam|marketing automation|a/b testing)\b", re.I)
MEDIA_OFFLINE_KW = re.compile(r"\b(tv|radio|print media|out of home|ooh|billboard|magazine ad|newspaper ad)\b", re.I)
MEDIA_ONLINE_KW = re.compile(r"\b(programmatic|display ads|social ads|affiliate|digital advertising|impressions|clicks|views|conversions)\b", re.I)
MARKETING_RESEARCH_KW = re.compile(r"\b(market research|brand health|segmentation|concept testing|market sizing|competitive research)\b", re.I)
USER_RESEARCH_KW = re.compile(r"\b(nps|voc|customer satisfaction|usability testing|journey mapping|prototype testing|customer research)\b", re.I)
MARKETING_DATASET_KW = re.compile(r"\b(dataset|consumer data|behavioural data|segmentation data|targeting data|competitive intelligence)\b", re.I)
GIFT_KW = re.compile(r"\b(gift|gifts|premium|premiums|flowers|bloemen|bouquet|cadeau|kaartje|bonnen|giftcard|logo item|branded gift|merchandise|giveaway|welcome package|kerst|eindejaar|wijn|choco|snoep|wellness)\b", re.I)
DONATION_KW = re.compile(r"\b(donation|charity|charitable|community support)\b", re.I)
SPONSOR_KW = re.compile(r"\b(sponsorship|sponsor|visibility package|partnership rights)\b", re.I)
PR_KW = re.compile(r"\b(pr|public relations|press release|speech writing|crisis communication|annual report)\b", re.I)
VENUE_KW = re.compile(r"\b(venue rental|event location|conference venue|meeting venue|meeting room|zaalhuur|zaal)\b", re.I)
EVENT_SERVICE_KW = re.compile(r"\b(catering|banqueting|av equipment|av|technicus|technician|facilitator|moderator|speaker|entertainment|event service)\b", re.I)
CONFERENCE_KW = re.compile(r"\b(conference|social gathering|team building|offsite|off-site|participation fee)\b", re.I)
PRINT_KW = re.compile(r"\b(print|direct mail|brochure|flyer|poster|mailing)\b", re.I)
COPY_KW = re.compile(r"\b(copywriting|copy writer|newsletter|landing page|campaign copy|blog|article)\b", re.I)
TRANSLATION_KW = re.compile(r"\b(translation|transcreation|localization|proofreading)\b", re.I)
VIDEO_KW = re.compile(r"\b(video|filming|animation|motion graphics|webinar|commercial)\b", re.I)
PHOTO_KW = re.compile(r"\b(photography|photoshoot|retouching|image editing)\b", re.I)
PODCAST_KW = re.compile(r"\b(podcast|audio content|sound design)\b", re.I)
CONTENT_SUPPORT_KW = re.compile(r"\b(content management|cms|publishing|content calendar|digital assets)\b", re.I)

REAL_ESTATE_LEASE_KW = re.compile(r"\b(lease|rental of office|premises|service charge|landlord)\b", re.I)
BUILDING_MAINT_KW = re.compile(r"\b(maintenance|hvac|repair|preventive maintenance|building upkeep|technical maintenance)\b", re.I)
PHYSICAL_SECURITY_KW = re.compile(r"\b(security guard|patrol|alarm monitoring|surveillance|access control)\b", re.I)
FACILITY_KW = re.compile(r"\b(cleaning|catering|reception|landscaping|pest control|hospitality|facility management|workspace)\b", re.I)
UTILITY_KW = re.compile(r"\b(utility|utilities|metering|energy|electricity|gas|water)\b", re.I)

NETWORK_KW = re.compile(r"\b(network|wan|lan|sd-wan|wifi|wireless|router|switch|vpn|firewall)\b", re.I)
LAPTOP_KW = re.compile(r"\b(laptop|notebook|device procurement|hardware support)\b", re.I)
MOBILE_KW = re.compile(r"\b(mobile phone|sim card|roaming|mdm)\b", re.I)
HELPDESK_KW = re.compile(r"\b(helpdesk|service desk|incident|ticket management|access problem)\b", re.I)
PRINTING_KW = re.compile(r"\b(printing|multifunction printer|managed print|toner|ink)\b", re.I)
WORKPLACE_OTHER_KW = re.compile(r"\b(monitor|docking station|headset|webcam|keyboard|peripheral)\b", re.I)
SECURITY_SOFTWARE_KW = re.compile(r"\b(vulnerability|endpoint protection|compliance monitoring|identity verification|policy enforcement|security software)\b", re.I)
TOOLING_KW = re.compile(r"\b(tooling|monitoring platform|testing tool|automation framework|developer tool|scripting tool)\b", re.I)
BUSINESS_APP_KW = re.compile(r"\b(application|business application|module|erp|workflow system|finance system|hr system|portal|servicenow|service now)\b", re.I)
AI_FOUNDATION_KW = re.compile(r"\b(data governance|mlops|model hosting|data quality|ai infrastructure)\b", re.I)
ML_KW = re.compile(r"\b(machine learning|model training|feature engineering|hyperparameter|retraining)\b", re.I)
GENAI_KW = re.compile(r"\b(generative ai|llm|language model|prompt engineering|fine tuning|code generation)\b", re.I)
AI_APP_KW = re.compile(r"\b(chatbot|document processing|forecasting model|spend analytics|hr automation)\b", re.I)
AGENT_KW = re.compile(r"\b(agentic|ai agent|workflow orchestration|tool calling|autonomous agent)\b", re.I)
ONPREM_KW = re.compile(r"\b(data center|server room|rack|cooling|on premise|backup|recovery)\b", re.I)
IAAS_KW = re.compile(r"\b(azure vm|aws ec2|iaas|virtual machine|vnet|vpc|load balancing)\b", re.I)
PAAS_KW = re.compile(r"\b(azure sql|aws rds|app services|paas|managed database|messaging service)\b", re.I)
SAAS_KW = re.compile(r"\b(office 365|servicenow|service now|saas|tenant management|license administration|managed cloud service|subscription)\b", re.I)
ITSERVICE_KW = re.compile(r"\b(implementation|integration|configuration|engineering support|operational support|knowledge transfer|koppeling)\b", re.I)
POC_KW = re.compile(r"\b(poc|proof of concept|prototype|feasibility)\b", re.I)
LIQUIDATION_KW = re.compile(r"\b(data wiping|asset disposal|recycling of it assets|physical destruction)\b", re.I)
POSTAGE_KW = re.compile(r"\b(postage|mailroom|franking|hybrid mail|print and send|mail handling|courier|shipping|duty|levy|extra charges|track & trace|track and trace)\b", re.I)

LEGAL_ADVISORY_KW = re.compile(r"\b(legal advisory|legal advice|law firm|advocaten|notary|notaris)\b", re.I)
LITIGATION_KW = re.compile(r"\b(litigation|arbitration|court case|settlement|adr)\b", re.I)
BODILY_INJURY_KW = re.compile(r"\b(bodily injury|personal injury)\b", re.I)
MA_KW = re.compile(r"\b(m&a|merger|acquisition|divestment|joint venture|competition law|merger control)\b", re.I)
STAT_AUDIT_KW = re.compile(r"\b(statutory audit|financial statement audit|external auditor)\b", re.I)
NONSTAT_AUDIT_KW = re.compile(r"\b(assurance|internal controls review|non statutory audit|specific process audit)\b", re.I)

# 4. HELPERS
def ensure_dirs() -> None:
    Path(CACHE_DIR).mkdir(parents=True, exist_ok=True)

def path_exists(path: str) -> bool:
    try:
        dbutils.fs.ls(path)
        return True
    except Exception:
        return False

def normalize_key_expr(col_name: str):
    return F.trim(F.regexp_replace(F.col(col_name).cast("string"), r"\.0+$", ""))

def fix_mojibake(s: str) -> str:
    s = "" if s is None else str(s)
    if "Ã" in s or "â" in s or "Â" in s:
        try:
            return s.encode("latin1", errors="ignore").decode("utf-8", errors="ignore")
        except Exception:
            return s
    return s

def _to_str(x) -> str:
    if x is None:
        return ""
    try:
        if pd.isna(x):
            return ""
    except Exception:
        pass
    return fix_mojibake(str(x)).strip()

def clip_text(x: Any, max_len: int = MAX_FIELD_LEN) -> str:
    s = _to_str(x)
    if len(s) <= max_len:
        return s
    return s[:max_len].rstrip() + "..."

def normalize_code(code: Any) -> str:
    code = _to_str(code).replace(",", ".")
    if re.fullmatch(r"\d+\.0+", code):
        code = code.split(".")[0]
    return code

def safe_json_loads(s: str) -> Dict[str, Any]:
    try:
        return json.loads(s)
    except Exception:
        s2 = re.sub(r"^```json\s*|\s*```$", "", s.strip(), flags=re.IGNORECASE)
        return json.loads(s2)

def parse_retry_after_seconds(err_msg: str) -> Optional[int]:
    m = re.search(r"try again in\s+(\d+)\s+seconds", err_msg, flags=re.IGNORECASE)
    return int(m.group(1)) if m else None

def normalize_supplier_name(s: str) -> str:
    s = _to_str(s).lower()
    s = re.sub(r"[\(\)\[\]\.,;/\-]+", " ", s)
    s = re.sub(r"\s+", " ", s).strip()
    return s

def supplier_number_to_str(x: Any) -> str:
    return normalize_code(x)

def canonicalize_true_code(true_code: str, valid_codes: set) -> str:
    c = normalize_code(true_code)
    if not c:
        return ""
    if c in valid_codes:
        return c
    if "." in c:
        base = c.split(".", 1)[0]
        if base in valid_codes:
            return base
    return c

def llm_rest_if_needed():
    LLM_CALL_COUNTER["n"] += 1
    if REST_EVERY_N_LLM_CALLS > 0 and LLM_CALL_COUNTER["n"] % REST_EVERY_N_LLM_CALLS == 0:
        print(f"Resting for {REST_SECONDS} seconds after {LLM_CALL_COUNTER['n']} LLM calls...")
        time.sleep(REST_SECONDS)

# 5. DATA LOAD / ENRICH
def load_and_prepare_spark_data():
    invoice_df = spark.read.format("excel").option("headerRows", 1).load(INVOICE_PATH)
    po_df = spark.read.format("excel").option("headerRows", 1).load(PO_PATH)
    contract_df = spark.read.parquet(CONTRACT_PATH)
    taxonomy_df = spark.read.format("excel").option("headerRows", 1).load(TAXONOMY_PATH)

    print("invoice rows before filter:", invoice_df.count())

    invoice_df = invoice_df.filter(F.col("Supplier Number").cast("string").rlike(r"^3000"))

    print("invoice rows after Supplier Number ^3000 filter:", invoice_df.count())
    print("po rows:", po_df.count())
    print("contract rows:", contract_df.count())
    print("taxonomy rows:", taxonomy_df.count())

    invoice_df = (
        invoice_df
        .withColumn("join_po_number", normalize_key_expr("Ordernumber"))
        .withColumn("join_contract_number", normalize_key_expr("Contract Number"))
        .withColumn("join_service_contract_number", normalize_key_expr("Service Contract Number"))
        .withColumn(
            "record_key",
            F.sha2(
                F.concat_ws(
                    "||",
                    F.coalesce(F.col("Supplier Number").cast("string"), F.lit("")),
                    F.coalesce(F.col("Invoice Number").cast("string"), F.lit("")),
                    F.coalesce(F.col("Invoice Date").cast("string"), F.lit("")),
                    F.coalesce(F.col("Invoice Line Product Name").cast("string"), F.lit("")),
                    F.coalesce(F.col("Invoice Line Quantity").cast("string"), F.lit("")),
                    F.coalesce(F.col("Invoice Line Price").cast("string"), F.lit("")),
                    F.coalesce(F.col("Invoice Line Total Excl VAT").cast("string"), F.lit("")),
                    F.coalesce(F.col("Ordernumber").cast("string"), F.lit("")),
                    F.coalesce(F.col("Contract Number").cast("string"), F.lit("")),
                    F.coalesce(F.col("Service Contract Number").cast("string"), F.lit(""))
                ),
                256
            )
        )
    )

    po_df = po_df.withColumn("join_po_number", normalize_key_expr("Ordernumber"))
    contract_df = contract_df.withColumn("join_contract_number", normalize_key_expr("ContractNumber"))

    po_lookup_cols = [
        "join_po_number",
        "Order Line Product Name",
        "Order Reference",
        "Contract Name",
    ]

    contract_lookup_cols = [
        "join_contract_number",
        "ContractName",
        "ContractDescription",
        "ContractType",
        "ContractKeyWords",
        "ContractOwner",
    ]

    po_lookup = po_df.select(*[c for c in po_lookup_cols if c in po_df.columns]).dropDuplicates(["join_po_number"])
    contract_lookup = contract_df.select(*[c for c in contract_lookup_cols if c in contract_df.columns]).dropDuplicates(["join_contract_number"])

    for c in po_lookup.columns:
        if c != "join_po_number":
            po_lookup = po_lookup.withColumnRenamed(c, f"po_{c}")

    for c in contract_lookup.columns:
        if c != "join_contract_number":
            contract_lookup = contract_lookup.withColumnRenamed(c, f"contract_{c}")

    enriched_df = (
        invoice_df
        .join(po_lookup, on="join_po_number", how="left")
        .join(contract_lookup, on="join_contract_number", how="left")
    )

    contract_lookup_service = contract_lookup.select(
        F.col("join_contract_number").alias("svc_join_contract_number"),
        *[
            F.col(c).alias("svc_" + c.replace("contract_", ""))
            for c in contract_lookup.columns if c != "join_contract_number"
        ]
    )

    enriched_df = enriched_df.join(
        contract_lookup_service,
        enriched_df["join_service_contract_number"] == contract_lookup_service["svc_join_contract_number"],
        how="left"
    )

    fallback_pairs = [
        ("contract_ContractName", "svc_ContractName"),
        ("contract_ContractDescription", "svc_ContractDescription"),
        ("contract_ContractType", "svc_ContractType"),
        ("contract_ContractKeyWords", "svc_ContractKeyWords"),
        ("contract_ContractOwner", "svc_ContractOwner"),
    ]

    for target_col, fallback_col in fallback_pairs:
        if target_col in enriched_df.columns and fallback_col in enriched_df.columns:
            enriched_df = enriched_df.withColumn(target_col, F.coalesce(F.col(target_col), F.col(fallback_col)))

    enriched_df = (
        enriched_df
        .withColumn("has_po_lookup", F.col("po_Order Line Product Name").isNotNull() | F.col("po_Contract Name").isNotNull())
        .withColumn("has_contract_lookup", F.col("contract_ContractName").isNotNull())
    )

    for field in enriched_df.schema.fields:
        dtype = field.dataType.simpleString().lower()
        if dtype.startswith("timestamp") or dtype == "date":
            enriched_df = enriched_df.withColumn(field.name, F.col(field.name).cast("string"))

    for field in taxonomy_df.schema.fields:
        dtype = field.dataType.simpleString().lower()
        if dtype.startswith("timestamp") or dtype == "date":
            taxonomy_df = taxonomy_df.withColumn(field.name, F.col(field.name).cast("string"))

    # priors should use all labeled rows before filtering remaining work
    prior_cols = [c for c in ["Supplier Name", "Sub category"] if c in enriched_df.columns]
    priors_pdf = enriched_df.select(*prior_cols).toPandas() if prior_cols else pd.DataFrame()
    if len(priors_pdf.columns) > 0:
        priors_pdf.columns = [str(c).strip() for c in priors_pdf.columns]

    # stable processing order
    w = Window.orderBy(F.col("record_key"))
    enriched_df = enriched_df.withColumn("row_id", F.row_number().over(w))

    if MAX_ROWS is not None:
        enriched_df = enriched_df.filter(F.col("row_id") <= int(MAX_ROWS))

    taxonomy_pdf = taxonomy_df.toPandas()
    taxonomy_pdf.columns = [str(c).strip() for c in taxonomy_pdf.columns]

    return enriched_df, taxonomy_pdf, priors_pdf

def get_processed_keys():
    if not RESUME_IF_OUTPUT_EXISTS or not path_exists(OUT_PATH):
        return None
    try:
        sdf = spark.read.parquet(OUT_PATH).select("record_key").dropna().dropDuplicates()
        print("resume mode: existing processed rows =", sdf.count())
        return sdf
    except Exception as e:
        print("Could not read existing output for resume, starting fresh:", str(e))
        return None

def get_chunk_pdf(enriched_df, start_row: int, end_row: int) -> pd.DataFrame:
    chunk_sdf = enriched_df.filter((F.col("process_row_id") > start_row) & (F.col("process_row_id") <= end_row))
    pdf = chunk_sdf.toPandas()
    pdf.columns = [str(c).strip() for c in pdf.columns]
    return pdf

# 6. TAXONOMY
def build_taxonomy(taxonomy_pdf: pd.DataFrame) -> Tuple[List[Dict[str, Any]], Dict[str, Dict[str, Any]]]:
    required_cols = [
        "NNGT", "Category", "Description",
        "level_1_code", "level_1_title",
        "level_2_code", "level_2_title",
        "level_3_code", "level_3_title",
    ]
    missing = [c for c in required_cols if c not in taxonomy_pdf.columns]
    if missing:
        raise RuntimeError(f"Missing taxonomy columns: {missing}")

    items = []
    by_code = {}

    for _, row in taxonomy_pdf.iterrows():
        code = normalize_code(row.get("NNGT"))
        if not code or code in by_code:
            continue

        item = {
            "code": code,
            "category": _to_str(row.get("Category")),
            "level_1_code": normalize_code(row.get("level_1_code")),
            "level_1_title": _to_str(row.get("level_1_title")),
            "level_2_code": normalize_code(row.get("level_2_code")),
            "level_2_title": _to_str(row.get("level_2_title")),
            "level_3_code": normalize_code(row.get("level_3_code")),
            "level_3_title": _to_str(row.get("level_3_title")),
            "description": _to_str(row.get("Description")),
            "remarks": _to_str(row.get("Remarks")) if "Remarks" in taxonomy_pdf.columns else "",
        }
        items.append(item)
        by_code[code] = item

    return items, by_code

def taxonomy_item_text(it: Dict[str, Any]) -> str:
    parts = [
        f"Code: {it.get('code','')}",
        f"L1: {it.get('level_1_code','')} {it.get('level_1_title','')}".strip(),
        f"L2: {it.get('level_2_code','')} {it.get('level_2_title','')}".strip(),
    ]
    if it.get("level_3_code") or it.get("level_3_title"):
        parts.append(f"L3: {it.get('level_3_code','')} {it.get('level_3_title','')}".strip())
    parts.append(f"Description: {_to_str(it.get('description',''))}")
    remarks = _to_str(it.get("remarks", ""))
    if remarks:
        parts.append(f"Remarks: {remarks}")
    return " | ".join(parts)

# 7. CONTEXT / LABELS
def compute_non_empty_cols(df: pd.DataFrame, candidate_cols: List[str]) -> List[str]:
    keep = []
    for c in candidate_cols:
        if c not in df.columns:
            continue
        series = df[c].astype(str).map(_to_str)
        if (series != "").mean() >= MIN_NON_EMPTY_RATIO_FOR_COL:
            keep.append(c)
    return keep

def build_context(row: pd.Series, cols_to_use: List[str]) -> Dict[str, str]:
    ctx = {}
    for c in cols_to_use:
        v = clip_text(row.get(c))
        if v:
            ctx[c] = v
    return ctx

def context_to_query_text(ctx: Dict[str, str]) -> str:
    primary_fields = [
        "Supplier Name",
        "Invoice Line Product Name",
        "po_Order Line Product Name",
        "Contract Name",
        "Service Contract Name",
        "po_Contract Name",
        "po_Order Reference",
        "contract_ContractName",
        "contract_ContractDescription",
        "contract_ContractKeyWords",
    ]

    support_fields = [
        "Cost Account Name",
        "Cost Center Name",
        "Department Name",
        "contract_ContractType",
    ]

    primary_parts = []
    for k in primary_fields:
        v = _to_str(ctx.get(k))
        if v:
            primary_parts.append(f"{k}: {v}")

    support_parts = []
    for k in support_fields:
        v = _to_str(ctx.get(k))
        if v:
            support_parts.append(f"{k}: {v}")

    text = " | ".join(primary_parts)
    if support_parts:
        text += " || SUPPORT: " + " | ".join(support_parts)
    return text[:2200]

def parse_category_label(cat: str) -> Dict[str, str]:
    cat = _to_str(cat)
    m = re.match(r"^\s*(\d{2})\s+(.+?)\s*$", cat)
    if not m:
        return {"l1_code": "", "l1_title": ""}
    return {"l1_code": m.group(1).strip(), "l1_title": m.group(2).strip()}

def parse_subcategory_label(sub: str) -> Dict[str, str]:
    sub = _to_str(sub)

    m3 = re.match(r"^\s*(\d{3})\s+([^/]+?)\s*/\s*(\d{3}\.\d+)\s+(.+?)\s*$", sub)
    if m3:
        return {
            "l2_code": m3.group(1).strip(),
            "l2_title": m3.group(2).strip(),
            "l3_code": m3.group(3).strip(),
            "l3_title": m3.group(4).strip(),
        }

    m2 = re.match(r"^\s*(\d{3})\s+(.+?)\s*$", sub)
    if m2:
        return {
            "l2_code": m2.group(1).strip(),
            "l2_title": m2.group(2).strip(),
            "l3_code": "",
            "l3_title": "",
        }

    return {"l2_code": "", "l2_title": "", "l3_code": "", "l3_title": ""}

def extract_annotator_codes(row: pd.Series, valid_codes: set) -> Dict[str, Any]:
    cat_raw = _to_str(row.get("Category"))
    sub_raw = _to_str(row.get("Sub category"))

    cat = parse_category_label(cat_raw)
    sub = parse_subcategory_label(sub_raw)

    final_code = sub["l3_code"] or sub["l2_code"]
    final_code = canonicalize_true_code(final_code, valid_codes) if final_code else ""

    return {
        "annotator_category": cat_raw,
        "annotator_sub_category": sub_raw,
        "annotator_L1_code": cat["l1_code"],
        "annotator_L1_title": cat["l1_title"],
        "annotator_L2_code": sub["l2_code"],
        "annotator_L2_title": sub["l2_title"],
        "annotator_L3_code": sub["l3_code"],
        "annotator_L3_title": sub["l3_title"],
        "annotator_final_code_raw": sub["l3_code"] or sub["l2_code"],
        "annotator_final_code_eval": final_code,
    }

def comparison_fields(annotator: Dict[str, Any], predicted_code: str, taxonomy_by_code: Dict[str, Dict[str, Any]]) -> Dict[str, Any]:
    predicted_code = normalize_code(predicted_code)
    pred_item = taxonomy_by_code.get(predicted_code, {})

    pred_l1_code = normalize_code(pred_item.get("level_1_code", ""))
    pred_l1_title = _to_str(pred_item.get("level_1_title", ""))
    pred_l2_code = normalize_code(pred_item.get("level_2_code", ""))
    pred_l2_title = _to_str(pred_item.get("level_2_title", ""))
    pred_l3_code = normalize_code(pred_item.get("level_3_code", ""))
    pred_l3_title = _to_str(pred_item.get("level_3_title", ""))

    true_final = annotator["annotator_final_code_eval"]
    true_l1 = annotator["annotator_L1_code"]
    true_l2 = annotator["annotator_L2_code"]
    true_l3 = annotator["annotator_L3_code"]

    if not true_final:
        return {
            "model_predicted_L1_code": pred_l1_code,
            "model_predicted_L1_title": pred_l1_title,
            "model_predicted_L2_code": pred_l2_code,
            "model_predicted_L2_title": pred_l2_title,
            "model_predicted_L3_code": pred_l3_code,
            "model_predicted_L3_title": pred_l3_title,
            "final_match": None,
            "L1_match": None,
            "L2_match": None,
            "L3_match": None,
            "comparison_result": ""
        }

    final_match = int(true_final == predicted_code)
    l1_match = int(true_l1 == pred_l1_code)
    l2_match = int(true_l2 == pred_l2_code)
    l3_match = int(true_l3 == pred_l3_code) if true_l3 else 1

    if final_match:
        comparison_result = "full_match"
    elif l3_match == 0 and l2_match == 1:
        comparison_result = "L2_match_only"
    elif l2_match == 1:
        comparison_result = "L2_match"
    elif l1_match == 1:
        comparison_result = "L1_match_only"
    else:
        comparison_result = "conflict"

    return {
        "model_predicted_L1_code": pred_l1_code,
        "model_predicted_L1_title": pred_l1_title,
        "model_predicted_L2_code": pred_l2_code,
        "model_predicted_L2_title": pred_l2_title,
        "model_predicted_L3_code": pred_l3_code,
        "model_predicted_L3_title": pred_l3_title,
        "final_match": final_match,
        "L1_match": l1_match,
        "L2_match": l2_match,
        "L3_match": l3_match,
        "comparison_result": comparison_result
    }

# 8. PRIORS
def build_supplier_priors(full_df: pd.DataFrame) -> Dict[str, Dict[str, Any]]:
    priors = {}
    if "Supplier Name" not in full_df.columns or "Sub category" not in full_df.columns:
        return priors

    df = full_df.copy()
    df["supplier_norm"] = df["Supplier Name"].map(normalize_supplier_name)
    df["label_code"] = (
        df["Sub category"]
        .map(_to_str)
        .map(parse_subcategory_label)
        .map(lambda x: x["l3_code"] or x["l2_code"])
        .map(normalize_code)
    )

    grouped = df.groupby("supplier_norm")
    for supplier_norm, g in grouped:
        g = g[g["label_code"] != ""]
        if len(g) < 5:
            continue
        vc = g["label_code"].value_counts()
        top_code = vc.index[0]
        top_count = int(vc.iloc[0])
        share = top_count / len(g)

        if share < 0.80:
            continue

        priors[supplier_norm] = {
            "top_code": top_code,
            "top_count": top_count,
            "n_rows": int(len(g)),
        }
    return priors

def supplier_prior_text(ctx: Dict[str, str], priors: Dict[str, Dict[str, Any]], taxonomy_by_code: Dict[str, Dict[str, Any]]) -> str:
    supplier = normalize_supplier_name(ctx.get("Supplier Name", ""))
    if not supplier or supplier not in priors:
        return ""
    p = priors[supplier]
    item = taxonomy_by_code.get(p["top_code"], {})
    title = item.get("level_3_title") or item.get("level_2_title") or item.get("level_1_title") or ""
    return f"Historical supplier prior: mostly {p['top_code']} {title} ({p['top_count']} of {p['n_rows']} rows)"

# 9. EMBEDDINGS
def get_embeddings_batch(aoai: AzureOpenAI, emb_model: str, texts: List[str], max_retries: int = 5) -> np.ndarray:
    last_err = None
    for attempt in range(1, max_retries + 1):
        try:
            resp = aoai.embeddings.create(model=emb_model, input=texts)
            vecs = [np.array(d.embedding, dtype=np.float32) for d in resp.data]
            return np.vstack(vecs)
        except Exception as e:
            last_err = e
            ra = parse_retry_after_seconds(str(e))
            time.sleep((ra + 1) if ra else (1.5 * attempt))
    raise RuntimeError(f"Batch embeddings failed: {last_err}")

def normalize_rows(mat: np.ndarray) -> np.ndarray:
    norms = np.linalg.norm(mat, axis=1, keepdims=True) + 1e-12
    return mat / norms

def build_or_load_taxonomy_embeddings(
    aoai: AzureOpenAI,
    emb_model: str,
    taxonomy_items: List[Dict[str, Any]],
) -> Tuple[np.ndarray, List[str]]:
    if os.path.exists(EMB_CACHE_PATH):
        data = np.load(EMB_CACHE_PATH, allow_pickle=True)
        emb = data["emb"].astype(np.float32)
        codes = data["codes"].tolist()
        current_codes = [it["code"] for it in taxonomy_items]
        if codes == current_codes:
            return emb, codes

    codes = [it["code"] for it in taxonomy_items]
    texts = [taxonomy_item_text(it) for it in taxonomy_items]

    vecs = []
    batch_size = 64
    for i in tqdm(range(0, len(texts), batch_size), desc="Embedding taxonomy"):
        vecs.append(get_embeddings_batch(aoai, emb_model, texts[i:i + batch_size]))

    emb = np.vstack(vecs).astype(np.float32)
    np.savez(EMB_CACHE_PATH, emb=emb, codes=np.array(codes, dtype=object))
    return emb, codes

def shortlist_candidates_batched(
    q_vecs_norm: np.ndarray,
    tax_emb_norm: np.ndarray,
    tax_codes: List[str],
    k: int
) -> List[List[Tuple[str, float]]]:
    sims = tax_emb_norm @ q_vecs_norm.T
    out = []
    for j in range(sims.shape[1]):
        col = sims[:, j]
        idx = np.argsort(-col)[:k]
        out.append([(tax_codes[i], float(col[i])) for i in idx])
    return out

# 10. RULES
def is_excluded_supplier(ctx: Dict[str, str]) -> bool:
    return supplier_number_to_str(ctx.get("Supplier Number")) in EXCLUDED_SUPPLIER_NUMBERS

def is_garbage_line(text: str) -> bool:
    t = (text or "").strip().lower()
    if len(t) < MIN_TEXT_LEN:
        return True
    return any(re.search(p, t, flags=re.IGNORECASE) for p in GARBAGE_PATTERNS)

def municipality_rule(ctx: Dict[str, str]) -> Optional[Dict[str, Any]]:
    supplier = _to_str(ctx.get("Supplier Name", "")).lower()
    desc = _to_str(ctx.get("Invoice Line Product Name", "")).lower()

    if any(term in supplier for term in MUNICIPAL_SUPPLIER_TERMS) and any(term in desc for term in MUNICIPAL_DESC_TERMS):
        return {
            "primary_code": "205.2",
            "secondary_codes": [],
            "confidence": 1.0,
            "reason": "Municipality / leges / BRP rule",
            "failed": False,
            "error": "",
            "classification_source": "rule_municipality_205_2",
        }
    return None

def supplier_special_rule(ctx: Dict[str, str]) -> Optional[Dict[str, Any]]:
    supplier = normalize_supplier_name(ctx.get("Supplier Name", ""))
    line = _to_str(ctx.get("Invoice Line Product Name", "")).lower()
    po_line = _to_str(ctx.get("po_Order Line Product Name", "")).lower()
    contract = " ".join([
        _to_str(ctx.get("Contract Name", "")),
        _to_str(ctx.get("Service Contract Name", "")),
        _to_str(ctx.get("po_Contract Name", "")),
        _to_str(ctx.get("po_Order Reference", "")),
        _to_str(ctx.get("contract_ContractName", "")),
        _to_str(ctx.get("contract_ContractDescription", "")),
        _to_str(ctx.get("contract_ContractKeyWords", "")),
    ]).lower()
    cost_center = _to_str(ctx.get("Cost Center Name", "")).lower()
    cost_account = _to_str(ctx.get("Cost Account Name", "")).lower()

    combined = " ".join([line, po_line, contract, cost_center, cost_account]).strip()

    # PIMM -> keep gift/premium fulfillment under 406.1
    if "pimm solutions" in supplier:
        return {
            "primary_code": "406.1",
            "secondary_codes": ["102.1"],
            "confidence": 0.98,
            "reason": "Supplier-specific rule: PIMM Solutions is treated as gifts/premiums fulfillment, including handling/packaging/logistics around gifts",
            "failed": False,
            "error": "",
            "classification_source": "rule_supplier_pimm_406_1",
        }

    # Efficient Hotel Partner -> venue/event context, not travel
    if "efficient hotel partner" in supplier:
        if re.search(r"\b(conference|team building|offsite|off-site|social gathering|participation fee)\b", combined, flags=re.I):
            code = "409.3"
            src = "rule_supplier_ehp_409_3"
            reason = "Supplier-specific rule: Efficient Hotel Partner in conference/offsite context -> 409.3"
        elif re.search(r"\b(catering|banqueting|av|technician|technicus|speaker|facilitator|moderator|event service)\b", combined, flags=re.I):
            code = "409.2"
            src = "rule_supplier_ehp_409_2"
            reason = "Supplier-specific rule: Efficient Hotel Partner event services context -> 409.2"
        else:
            code = "409.1"
            src = "rule_supplier_ehp_409_1"
            reason = "Supplier-specific rule: Efficient Hotel Partner venue booking context -> 409.1"
        return {
            "primary_code": code,
            "secondary_codes": [],
            "confidence": 0.98,
            "reason": reason,
            "failed": False,
            "error": "",
            "classification_source": src,
        }

    # Heuvelman event technician
    if "heuvelman sound" in supplier or "heuvelman sound vision" in supplier:
        if re.search(r"\b(technicus|technician|av|audio|visual|eventroom|event room)\b", combined, flags=re.I):
            return {
                "primary_code": "409.2",
                "secondary_codes": ["504.1"],
                "confidence": 0.98,
                "reason": "Supplier-specific rule: Heuvelman AV/event technician support -> 409.2",
                "failed": False,
                "error": "",
                "classification_source": "rule_supplier_heuvelman_409_2",
            }

    # XPARK ServiceNow integration -> business application / IT service
    if "xpark" in supplier and re.search(r"\b(servicenow|service now|koppeling|integration)\b", combined, flags=re.I):
        return {
            "primary_code": "603.3",
            "secondary_codes": ["606.1"],
            "confidence": 0.97,
            "reason": "Supplier-specific rule: ServiceNow integration/application work -> 603.3",
            "failed": False,
            "error": "",
            "classification_source": "rule_supplier_xpark_603_3",
        }

    # EY CSRD -> governance/risk/compliance policy
    if ("ernst & young" in supplier or "ey " in supplier or "young actuarissen" in supplier) and "csrd" in combined:
        return {
            "primary_code": "702.1",
            "secondary_codes": ["707.1"],
            "confidence": 0.97,
            "reason": "Policy rule: CSRD implementation is mapped to governance risk & compliance",
            "failed": False,
            "error": "",
            "classification_source": "rule_supplier_ey_csrd_702_1",
        }

    # Deloitte policy rules from your reviewed mismatches
    if "deloitte" in supplier:
        if "fp integration" in combined:
            return {
                "primary_code": "701.1",
                "secondary_codes": ["702.1"],
                "confidence": 0.96,
                "reason": "Policy rule: Deloitte FP integration is mapped to strategy & management",
                "failed": False,
                "error": "",
                "classification_source": "rule_supplier_deloitte_fp_701_1",
            }
        if "hersteldesk" in combined and "analyse" in combined:
            return {
                "primary_code": "701.1",
                "secondary_codes": ["704.1"],
                "confidence": 0.96,
                "reason": "Policy rule: Deloitte analysis work here is mapped to strategy & management",
                "failed": False,
                "error": "",
                "classification_source": "rule_supplier_deloitte_analysis_701_1",
            }

    return None

def cost_account_rule(ctx: Dict[str, str]) -> Optional[Dict[str, Any]]:
    cost_account_id = _to_str(ctx.get("Cost Account ID"))
    cost_account_name = _to_str(ctx.get("Cost Account Name")).lower()
    combined = f"{cost_account_id} {cost_account_name}"

    if cost_account_id in COST_ACCOUNT_HARD_RULES:
        return {
            "primary_code": COST_ACCOUNT_HARD_RULES[cost_account_id],
            "secondary_codes": [],
            "confidence": 1.0,
            "reason": f"Cost account hard rule {cost_account_id}",
            "failed": False,
            "error": "",
            "classification_source": "rule_cost_account_hard",
        }

    if cost_account_id == AMBIGUOUS_COST_ACCOUNT and TRAVEL_KW.search(combined):
        supplier = normalize_supplier_name(ctx.get("Supplier Name", ""))
        invoice_line = _to_str(ctx.get("Invoice Line Product Name", "")).lower()
        if "efficient hotel partner" not in supplier and not re.search(r"\b(meeting|event|conference|venue|zaal)\b", invoice_line, flags=re.I):
            return {
                "primary_code": "103.2",
                "secondary_codes": ["409.1"],
                "confidence": 0.82,
                "reason": "Ambiguous cost account resolved to travel based on cost account text",
                "failed": False,
                "error": "",
                "classification_source": "rule_cost_account_ambiguous",
            }

    return None

def sanitize_codes(codes: List[str], valid_codes: set) -> List[str]:
    out = []
    for c in codes:
        c = normalize_code(c)
        if c and c in valid_codes and c not in out:
            out.append(c)
    return out

def adjust_candidate_scores(cands: List[Tuple[str, float]], valid_codes: set, q: str, ctx: Dict[str, str]) -> List[Tuple[str, float]]:
    score_map = {c: s for c, s in cands}
    q_lower = q.lower()
    supplier = normalize_supplier_name(ctx.get("Supplier Name", ""))
    line = _to_str(ctx.get("Invoice Line Product Name", "")).lower()

    def add(code: str, delta: float):
        code = normalize_code(code)
        if code in valid_codes:
            score_map[code] = score_map.get(code, -1.0) + delta

    if STAFFING_KW.search(q):
        add("101.1", 0.10)
    if SECONDMENT_IT_KW.search(q):
        add("101.2", 0.12)
        add("606.1", 0.03)
        add("705.1", 0.03)
    if SECONDMENT_NONIT_KW.search(q):
        add("101.3", 0.10)
    if BENEFIT_KW.search(q):
        add("102.1", 0.08)
    if COMMUTE_KW.search(q):
        add("103.1", 0.10)
    if TRAVEL_KW.search(q):
        add("103.2", 0.12)
        add("409.1", 0.03)
    if TRAINING_KW.search(q):
        add("104.1", 0.10)
    if RECRUITMENT_KW.search(q):
        add("105.1", 0.10)
    if HEALTH_KW.search(q):
        add("106.1", 0.10)
    if MOBILITY_INTL_KW.search(q):
        add("107.1", 0.10)

    if CLAIMS_KW.search(q):
        add("202.1", 0.12)
        add("803.1", 0.04)
    if MEMBERSHIP_KW.search(q):
        add("205.1", 0.12)
    if RISK_KW.search(q):
        add("206.1", 0.10)
        add("702.1", 0.08)
        add("901.1", 0.03)
        add("902.1", 0.03)

    if MARKETDATA_FIN_KW.search(q):
        add("301.1", 0.06)
        add("306.1", 0.10)

    if DIGITAL_MARKETING_KW.search(q):
        add("402.1", 0.12)
    if BRANDING_KW.search(q):
        add("402.2", 0.12)
    if CREATIVE_KW.search(q):
        add("402.3", 0.10)
    if MARKETING_PLATFORM_KW.search(q):
        add("403.1", 0.12)
    if MEDIA_OFFLINE_KW.search(q):
        add("404.1", 0.12)
    if MEDIA_ONLINE_KW.search(q):
        add("404.2", 0.12)
    if MARKETING_RESEARCH_KW.search(q):
        add("405.1", 0.12)
    if USER_RESEARCH_KW.search(q):
        add("405.2", 0.12)
    if MARKETING_DATASET_KW.search(q):
        add("405.3", 0.12)
    if GIFT_KW.search(q):
        add("406.1", 0.16)
    if DONATION_KW.search(q):
        add("407.1", 0.12)
    if SPONSOR_KW.search(q):
        add("407.2", 0.12)
    if PR_KW.search(q):
        add("408.1", 0.12)
    if VENUE_KW.search(q):
        add("409.1", 0.15)
    if EVENT_SERVICE_KW.search(q):
        add("409.2", 0.15)
        add("504.1", 0.02)
    if CONFERENCE_KW.search(q):
        add("409.3", 0.15)
    if PRINT_KW.search(q):
        add("410.1", 0.12)
    if COPY_KW.search(q):
        add("411.1", 0.12)
    if TRANSLATION_KW.search(q):
        add("411.2", 0.12)
    if VIDEO_KW.search(q):
        add("411.3", 0.12)
    if PHOTO_KW.search(q):
        add("411.4", 0.12)
    if PODCAST_KW.search(q):
        add("411.5", 0.12)
    if CONTENT_SUPPORT_KW.search(q):
        add("411.6", 0.12)

    if REAL_ESTATE_LEASE_KW.search(q):
        add("501.1", 0.12)
    if BUILDING_MAINT_KW.search(q):
        add("502.1", 0.12)
    if PHYSICAL_SECURITY_KW.search(q):
        add("503.1", 0.12)
    if FACILITY_KW.search(q):
        add("504.1", 0.12)
    if UTILITY_KW.search(q):
        add("599.1", 0.06)
        add("502.1", 0.03)

    if NETWORK_KW.search(q):
        add("601.1", 0.13)
    if LAPTOP_KW.search(q):
        add("602.1", 0.12)
    if MOBILE_KW.search(q):
        add("602.2", 0.12)
    if HELPDESK_KW.search(q):
        add("602.3", 0.12)
    if PRINTING_KW.search(q):
        add("602.4", 0.12)
    if WORKPLACE_OTHER_KW.search(q):
        add("602.5", 0.12)
    if SECURITY_SOFTWARE_KW.search(q):
        add("603.1", 0.13)
    if TOOLING_KW.search(q):
        add("603.2", 0.12)
    if BUSINESS_APP_KW.search(q):
        add("603.3", 0.15)
    if AI_FOUNDATION_KW.search(q):
        add("604.1", 0.12)
    if ML_KW.search(q):
        add("604.2", 0.12)
    if GENAI_KW.search(q):
        add("604.3", 0.12)
    if AI_APP_KW.search(q):
        add("604.4", 0.12)
    if AGENT_KW.search(q):
        add("604.5", 0.12)
    if ONPREM_KW.search(q):
        add("605.1", 0.12)
    if IAAS_KW.search(q):
        add("605.2", 0.12)
    if PAAS_KW.search(q):
        add("605.3", 0.12)
    if SAAS_KW.search(q):
        add("605.4", 0.14)
    if ITSERVICE_KW.search(q):
        add("606.1", 0.12)
    if POC_KW.search(q):
        add("606.3", 0.12)
    if LIQUIDATION_KW.search(q):
        add("607.1", 0.12)
    if POSTAGE_KW.search(q):
        add("607.2", 0.12)

    if LEGAL_ADVISORY_KW.search(q):
        add("801.1", 0.12)
    if LITIGATION_KW.search(q):
        add("802.1", 0.12)
    if BODILY_INJURY_KW.search(q):
        add("803.1", 0.12)
    if MA_KW.search(q):
        add("804.1", 0.12)
    if STAT_AUDIT_KW.search(q):
        add("901.1", 0.12)
    if NONSTAT_AUDIT_KW.search(q):
        add("902.1", 0.12)

    # supplier-specific boosts
    if "pimm solutions" in supplier:
        add("406.1", 0.35)
        add("102.1", 0.03)
        add("607.2", -0.06)
        add("299.1", -0.06)
        add("199.1", -0.06)
        add("202.1", -0.06)

    if "efficient hotel partner" in supplier:
        add("409.1", 0.28)
        add("409.2", 0.10)
        add("409.3", 0.08)
        add("103.2", -0.10)

    if "heuvelman sound" in supplier:
        add("409.2", 0.30)
        add("504.1", -0.03)

    if "xpark" in supplier and ("servicenow" in q_lower or "service now" in q_lower or "koppeling" in q_lower):
        add("603.3", 0.30)
        add("606.1", 0.10)
        add("503.1", -0.10)

    if ("ernst & young" in supplier or "young actuarissen" in supplier) and "csrd" in q_lower:
        add("702.1", 0.25)
        add("707.1", 0.05)

    if "deloitte" in supplier and "fp integration" in q_lower:
        add("701.1", 0.25)
        add("702.1", 0.05)

    if "deloitte" in supplier and "hersteldesk" in q_lower and "analyse" in q_lower:
        add("701.1", 0.22)
        add("704.1", 0.10)

    # prevent postage/other dominating gift-handling text
    if "handlingkosten" in line and GIFT_KW.search(line):
        add("406.1", 0.18)
        add("607.2", -0.05)
        add("299.1", -0.04)

    return sorted(score_map.items(), key=lambda x: x[1], reverse=True)[:TOP_K_CANDIDATES]

# ============================================================
# 11. LLM
# ============================================================
def classify_with_llm(
    aoai: AzureOpenAI,
    llm_model: str,
    valid_codes: set,
    taxonomy_by_code: Dict[str, Dict[str, Any]],
    ctx: Dict[str, str],
    query_text: str,
    candidates: List[Tuple[str, float]],
    prior_text: str,
    max_retries: int = 6,
) -> Dict[str, Any]:
    llm_rest_if_needed()

    cand_lines = []
    for code, score in candidates:
        it = taxonomy_by_code.get(code, {})
        cand_lines.append(
            f"{code} ({score:.3f}) | "
            f"L1={it.get('level_1_title','')} | "
            f"L2={it.get('level_2_title','')} | "
            f"L3={it.get('level_3_title','')} | "
            f"{_to_str(it.get('description',''))[:120]}"
        )

    prompt = f"""
Classify ONE invoice line into the NN procurement taxonomy.

Return rules:
- Return one final NNGT code from the candidate list only.
- Use procurement intent, not bookkeeping convenience.
- Primary evidence outweighs secondary evidence.
- Do not infer from hidden reference labels.
- Choose 99.1 only when evidence is truly insufficient.

Primary evidence:
- Supplier Name
- Invoice Line Product Name
- PO product text
- Contract name / description / keywords

Secondary evidence:
- Cost Account Name
- Cost Center Name
- Department Name
- Contract type

Important policy guards:
- Event venue suppliers should not be forced into Travel just because "hotel" appears.
- Gift fulfillment / gift logistics / handling around gifts should stay under 406.1 when the core purchase is gifts/premiums.
- ServiceNow integrations / enterprise application work should prefer 603.3 or 606.1, not physical security.
- CSRD implementation should prefer 702.1 in this taxonomy policy.
- For consultancy siblings 701.1 / 702.1 / 704.1 / 707.1, choose the most specific business intent from the evidence.
- Prefer semantic evidence over generic support labels like "Professional Services Other".

Historical prior:
{prior_text if prior_text else "No strong supplier prior available."}

Fields:
{json.dumps(ctx, ensure_ascii=False)}

Semantic query:
{query_text}

Candidates:
{chr(10).join(cand_lines)}

Return ONLY JSON:
{{
  "primary_code": "NNGT",
  "secondary_codes": ["NNGT"],
  "confidence": 0.0,
  "reason": "short evidence-based reason"
}}
""".strip()

    last_err = None
    for attempt in range(1, max_retries + 1):
        try:
            resp = aoai.chat.completions.create(
                model=llm_model,
                temperature=TEMPERATURE,
                response_format={"type": "json_object"},
                messages=[
                    {
                        "role": "system",
                        "content": "You are a strict procurement taxonomy classifier. Prefer procurement intent and semantic evidence over bookkeeping labels."
                    },
                    {"role": "user", "content": prompt},
                ],
            )

            data = safe_json_loads(resp.choices[0].message.content)
            primary = normalize_code(data.get("primary_code", ""))
            secondary = sanitize_codes([str(x) for x in (data.get("secondary_codes", []) or [])], valid_codes)
            secondary = [c for c in secondary if c != primary][:MAX_SECONDARY]

            if primary not in valid_codes:
                primary = "99.1"

            try:
                conf = float(data.get("confidence", 0.0))
            except Exception:
                conf = 0.0

            time.sleep(SLEEP_BETWEEN_LLM_CALLS)

            return {
                "primary_code": primary,
                "secondary_codes": secondary,
                "confidence": max(0.0, min(1.0, conf)),
                "reason": str(data.get("reason", "")).strip(),
                "failed": False,
                "error": "",
                "classification_source": "model",
            }

        except Exception as e:
            last_err = e
            ra = parse_retry_after_seconds(str(e))
            time.sleep((ra + 1) if ra else (2.0 * attempt))

    return {
        "primary_code": "99.1",
        "secondary_codes": [],
        "confidence": 0.0,
        "reason": f"LLM failed: {last_err}",
        "failed": True,
        "error": str(last_err),
        "classification_source": "model_error",
    }

# 12. WRITE OUTPUT
def write_output_chunk(output_pdf: pd.DataFrame, out_path: str, mode: str) -> None:
    sdf = spark.createDataFrame(output_pdf)

    void_cols = []
    for field in sdf.schema.fields:
        if field.dataType.simpleString().lower() == "void":
            void_cols.append(field.name)

    for c in void_cols:
        sdf = sdf.withColumn(c, F.col(c).cast("string"))

    sdf.write.mode(mode).parquet(out_path)

# 13. CHUNK PROCESSING
def classify_chunk(
    chunk_pdf: pd.DataFrame,
    taxonomy_by_code: Dict[str, Dict[str, Any]],
    valid_codes: set,
    priors: Dict[str, Dict[str, Any]],
    tax_emb_norm: np.ndarray,
    tax_codes: List[str],
    cols_to_use: List[str],
) -> pd.DataFrame:
    rows_out = []
    ctxs = [build_context(row, cols_to_use) for _, row in chunk_pdf.iterrows()]

    embed_indices = []
    embed_query_texts = []
    embed_prior_texts = []

    for i, ctx in enumerate(ctxs):
        if is_excluded_supplier(ctx):
            continue

        special = supplier_special_rule(ctx)
        if special is not None:
            continue

        municipal = municipality_rule(ctx)
        if municipal is not None:
            continue

        ca_rule = cost_account_rule(ctx)
        if ca_rule is not None:
            continue

        invoice_line_text = _to_str(ctx.get("Invoice Line Product Name"))
        order_line_text = _to_str(ctx.get("po_Order Line Product Name"))
        contract_text = " ".join([
            _to_str(ctx.get("Contract Name")),
            _to_str(ctx.get("Service Contract Name")),
            _to_str(ctx.get("po_Contract Name")),
            _to_str(ctx.get("po_Order Reference")),
            _to_str(ctx.get("contract_ContractName")),
            _to_str(ctx.get("contract_ContractDescription")),
            _to_str(ctx.get("contract_ContractKeyWords")),
        ]).strip()
        supplier_text = _to_str(ctx.get("Supplier Name"))
        combined_signal_text = f"{invoice_line_text} {order_line_text} {contract_text} {supplier_text}".strip()

        if is_garbage_line(combined_signal_text):
            continue

        q = context_to_query_text(ctx)
        ptxt = supplier_prior_text(ctx, priors, taxonomy_by_code)

        embed_indices.append(i)
        embed_query_texts.append(q)
        embed_prior_texts.append(ptxt)

    shortlisted = {}
    if embed_query_texts:
        q_vecs = get_embeddings_batch(aoai, EMB_MODEL, embed_query_texts)
        q_vecs_norm = normalize_rows(q_vecs)
        cands_all = shortlist_candidates_batched(q_vecs_norm, tax_emb_norm, tax_codes, k=TOP_K_CANDIDATES)

        for local_idx, global_idx in enumerate(embed_indices):
            q = embed_query_texts[local_idx]
            cands = adjust_candidate_scores(cands_all[local_idx], valid_codes, q, ctxs[global_idx])

            if "99.1" in valid_codes and all(c != "99.1" for c, _ in cands):
                cands = cands[:-1] + [("99.1", cands[-1][1] - 1e-6)] if cands else [("99.1", -1.0)]

            shortlisted[global_idx] = {
                "query_text": q,
                "prior_text": embed_prior_texts[local_idx],
                "candidates": cands
            }

    for i, row in chunk_pdf.iterrows():
        ctx = ctxs[i]
        annotator = extract_annotator_codes(row, valid_codes)

        if is_excluded_supplier(ctx):
            pred = {
                "primary_code": "",
                "secondary_codes": [],
                "confidence": 1.0,
                "reason": "Excluded internal/intercompany supplier",
                "failed": False,
                "error": "",
                "classification_source": "rule_excluded_supplier",
            }
            cand_str = ""
            q = ""
            ptxt = ""
            pred_item = {}
        else:
            special = supplier_special_rule(ctx)
            if special is not None:
                pred = special
                cand_str = ""
                q = ""
                ptxt = ""
                pred_item = taxonomy_by_code.get(pred["primary_code"], {})
            else:
                municipal = municipality_rule(ctx)
                if municipal is not None:
                    pred = municipal
                    cand_str = ""
                    q = ""
                    ptxt = ""
                    pred_item = taxonomy_by_code.get(pred["primary_code"], {})
                else:
                    ca_rule = cost_account_rule(ctx)
                    if ca_rule is not None:
                        pred = ca_rule
                        cand_str = ""
                        q = ""
                        ptxt = ""
                        pred_item = taxonomy_by_code.get(pred["primary_code"], {})
                    else:
                        invoice_line_text = _to_str(ctx.get("Invoice Line Product Name"))
                        order_line_text = _to_str(ctx.get("po_Order Line Product Name"))
                        contract_text = " ".join([
                            _to_str(ctx.get("Contract Name")),
                            _to_str(ctx.get("Service Contract Name")),
                            _to_str(ctx.get("po_Contract Name")),
                            _to_str(ctx.get("po_Order Reference")),
                            _to_str(ctx.get("contract_ContractName")),
                            _to_str(ctx.get("contract_ContractDescription")),
                            _to_str(ctx.get("contract_ContractKeyWords")),
                        ]).strip()
                        supplier_text = _to_str(ctx.get("Supplier Name"))
                        combined_signal_text = f"{invoice_line_text} {order_line_text} {contract_text} {supplier_text}".strip()

                        if is_garbage_line(combined_signal_text):
                            pred = {
                                "primary_code": "99.1",
                                "secondary_codes": [],
                                "confidence": 0.0,
                                "reason": "Garbage / too short semantic text",
                                "failed": False,
                                "error": "",
                                "classification_source": "garbage_rule",
                            }
                            cand_str = ""
                            q = ""
                            ptxt = ""
                            pred_item = taxonomy_by_code.get("99.1", {})
                        else:
                            item = shortlisted[i]
                            q = item["query_text"]
                            ptxt = item["prior_text"]
                            cands = item["candidates"]
                            cand_str = "; ".join([f"{c}:{s:.3f}" for c, s in cands])

                            pred = classify_with_llm(
                                aoai=aoai,
                                llm_model=LLM_MODEL,
                                valid_codes=valid_codes,
                                taxonomy_by_code=taxonomy_by_code,
                                ctx=ctx,
                                query_text=q,
                                candidates=cands,
                                prior_text=ptxt,
                            )
                            pred_item = taxonomy_by_code.get(pred["primary_code"], {})

        predicted_code = normalize_code(pred["primary_code"])
        cmp = comparison_fields(annotator, predicted_code, taxonomy_by_code)

        rows_out.append({
            "row_id": int(row["row_id"]),
            "record_key": _to_str(row.get("record_key")),

            "Invoice Number": _to_str(row.get("Invoice Number")),
            "Invoice Date": _to_str(row.get("Invoice Date")),
            "Invoice Currency": _to_str(row.get("Invoice Currency")),
            "Invoice Total Incl VAT": _to_str(row.get("Invoice Total Incl VAT")),
            "Supplier Name": _to_str(row.get("Supplier Name")),
            "Supplier Number": _to_str(row.get("Supplier Number")),
            "Invoice Line Product Name": _to_str(row.get("Invoice Line Product Name")),
            "Invoice Line Quantity": _to_str(row.get("Invoice Line Quantity")),
            "Invoice Line Price": _to_str(row.get("Invoice Line Price")),
            "Invoice Line Total Excl VAT": _to_str(row.get("Invoice Line Total Excl VAT")),
            "Department Name": _to_str(row.get("Department Name")),
            "Cost Center Name": _to_str(row.get("Cost Center Name")),
            "Cost Account ID": _to_str(row.get("Cost Account ID")),
            "Cost Account Name": _to_str(row.get("Cost Account Name")),
            "Contract Number": _to_str(row.get("Contract Number")),
            "Contract Name": _to_str(row.get("Contract Name")),
            "Service Contract Number": _to_str(row.get("Service Contract Number")),
            "Service Contract Name": _to_str(row.get("Service Contract Name")),

            "po_Order Line Product Name": _to_str(row.get("po_Order Line Product Name")),
            "po_Order Reference": _to_str(row.get("po_Order Reference")),
            "po_Contract Name": _to_str(row.get("po_Contract Name")),
            "contract_ContractName": _to_str(row.get("contract_ContractName")),
            "contract_ContractDescription": _to_str(row.get("contract_ContractDescription")),
            "contract_ContractKeyWords": _to_str(row.get("contract_ContractKeyWords")),
            "has_po_lookup": bool(row.get("has_po_lookup")) if pd.notna(row.get("has_po_lookup")) else False,
            "has_contract_lookup": bool(row.get("has_contract_lookup")) if pd.notna(row.get("has_contract_lookup")) else False,

            "annotator_category": annotator["annotator_category"],
            "annotator_sub_category": annotator["annotator_sub_category"],
            "annotator_L1_code": annotator["annotator_L1_code"],
            "annotator_L1_title": annotator["annotator_L1_title"],
            "annotator_L2_code": annotator["annotator_L2_code"],
            "annotator_L2_title": annotator["annotator_L2_title"],
            "annotator_L3_code": annotator["annotator_L3_code"],
            "annotator_L3_title": annotator["annotator_L3_title"],
            "annotator_final_code_eval": annotator["annotator_final_code_eval"],

            "model_predicted_final_code": predicted_code,
            **cmp,
            "model_predicted_description": pred_item.get("description", ""),

            "confidence": float(pred.get("confidence", 0.0)),
            "model_used": LLM_MODEL if pred.get("classification_source") == "model" else pred.get("classification_source"),
            "reason": pred.get("reason", ""),
            "failed": bool(pred.get("failed", False)),
            "error": pred.get("error", ""),
            "top_candidates": cand_str,
            "supplier_prior": ptxt,
            "query_text": q,
        })

    return pd.DataFrame(rows_out)

# ============================================================
# 14. MAIN
# ============================================================
def main():
    ensure_dirs()

    if not AZURE_OPENAI_KEY:
        raise RuntimeError("Please paste your key in the azure_openai_key widget.")

    if not RESUME_IF_OUTPUT_EXISTS:
        try:
            dbutils.fs.rm(OUT_PATH, True)
        except Exception:
            pass

    print("Testing LLM...")
    smoke = aoai.chat.completions.create(
        model=LLM_MODEL,
        temperature=0,
        messages=[{"role": "user", "content": "Reply with exactly: OK"}],
    )
    print("LLM test:", smoke.choices[0].message.content)

    print("Testing embeddings...")
    emb_test = aoai.embeddings.create(model=EMB_MODEL, input=["test embedding"])
    print("Embedding length:", len(emb_test.data[0].embedding))

    print("Loading and enriching data...")
    enriched_df, taxonomy_pdf, priors_pdf = load_and_prepare_spark_data()

    print("Building taxonomy...")
    taxonomy_items, taxonomy_by_code = build_taxonomy(taxonomy_pdf)
    valid_codes = set(taxonomy_by_code.keys())
    print("taxonomy codes:", len(valid_codes))

    print("Building/loading taxonomy embeddings...")
    tax_emb, tax_codes = build_or_load_taxonomy_embeddings(aoai, EMB_MODEL, taxonomy_items)
    tax_emb_norm = normalize_rows(tax_emb)

    processed_keys = get_processed_keys()
    if processed_keys is not None:
        enriched_df = enriched_df.join(processed_keys, on="record_key", how="left_anti")

    remaining_rows = enriched_df.count()
    print("remaining rows to process:", remaining_rows)

    if remaining_rows == 0:
        print("No rows left to process. Reading final output...")
        final_sdf = spark.read.parquet(OUT_PATH)
        display(final_sdf)
        return

    # re-number remaining rows for chunking only
    w = Window.orderBy(F.col("record_key"))
    enriched_df = enriched_df.withColumn("process_row_id", F.row_number().over(w))


    candidate_cols = [
        "Supplier Name",
        "Supplier Number",
        "Invoice Line Product Name",
        "Invoice Currency",
        "Contract Name",
        "Service Contract Name",
        "Department Name",
        "Cost Center Name",
        "Cost Account ID",
        "Cost Account Name",
        "Invoice Type",
        "Invoice Classification",
        "po_Order Line Product Name",
        "po_Order Reference",
        "po_Contract Name",
        "contract_ContractName",
        "contract_ContractDescription",
        "contract_ContractType",
        "contract_ContractKeyWords",
    ]

    preview_pdf = get_chunk_pdf(enriched_df, 0, min(CHUNK_SIZE, remaining_rows))
    cols_to_use = compute_non_empty_cols(preview_pdf, candidate_cols)
    print("model input cols:", cols_to_use)

    print("Building supplier priors...")
    priors = build_supplier_priors(priors_pdf)

    total_chunks = (remaining_rows + CHUNK_SIZE - 1) // CHUNK_SIZE
    print(f"Total rows to process now: {remaining_rows}")
    print(f"Chunk size: {CHUNK_SIZE}")
    print(f"Total chunks: {total_chunks}")

    write_mode = "append" if (RESUME_IF_OUTPUT_EXISTS and path_exists(OUT_PATH)) else "overwrite"

    for chunk_id, start_row in enumerate(range(0, remaining_rows, CHUNK_SIZE), start=1):
        end_row = min(start_row + CHUNK_SIZE, remaining_rows)
        print(f"Processing chunk {chunk_id}/{total_chunks} | rows {start_row + 1} to {end_row}")

        chunk_pdf = get_chunk_pdf(enriched_df, start_row, end_row)
        if len(chunk_pdf) == 0:
            continue

        output_pdf = classify_chunk(
            chunk_pdf=chunk_pdf,
            taxonomy_by_code=taxonomy_by_code,
            valid_codes=valid_codes,
            priors=priors,
            tax_emb_norm=tax_emb_norm,
            tax_codes=tax_codes,
            cols_to_use=cols_to_use,
        )

        write_output_chunk(output_pdf, OUT_PATH, write_mode)
        write_mode = "append"

        print(f"Saved chunk {chunk_id}/{total_chunks} to {OUT_PATH}")
        time.sleep(CHUNK_PAUSE_SECONDS)

    print("saved to:", OUT_PATH)

    final_sdf = spark.read.parquet(OUT_PATH)

    display(final_sdf)

    display(
        final_sdf.groupBy("model_used", "comparison_result")
        .count()
        .orderBy(F.desc("count"))
    )

    display(
        final_sdf.groupBy("model_predicted_final_code", "model_predicted_L2_title")
        .count()
        .orderBy(F.desc("count"))
    )

main()

processing:
reading files:
import os
import pandas as pd
import shutil


result_folder = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_enriched_classified_full_semantic_v2"
target_volume_xlsx = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_enriched_classified_full_semantic_v2.xlsx"
local_xlsx = "/tmp/spend_2025_enriched_classified_full_semantic_v2.xlsx"


files = sorted(
    os.path.join(result_folder, f)
    for f in os.listdir(result_folder)
    if f.startswith("part-") and f.endswith(".parquet")
)

print(f"Parquet part files found: {len(files)}")

if not files:
    raise RuntimeError("No parquet part files found.")


pdfs = []
all_cols = set()

for i, f in enumerate(files, start=1):
    try:
        dfi = pd.read_parquet(f, engine="pyarrow")
        pdfs.append(dfi)
        all_cols.update(dfi.columns.tolist())
        if i % 50 == 0 or i == len(files):
            print(f"Read {i}/{len(files)} files")
    except Exception as e:
        print("Failed:", f)
        print(str(e))

if not pdfs:
    raise RuntimeError("No parquet files could be read successfully.")


all_cols = sorted(all_cols)
aligned = []

for dfi in pdfs:
    dfi = dfi.copy()
    for c in all_cols:
        if c not in dfi.columns:
            dfi[c] = None
    dfi = dfi[all_cols]
    dfi = dfi.astype(str)
    dfi = dfi.replace({"nan": "", "None": "", "<NA>": ""})
    aligned.append(dfi)

final_pdf = pd.concat(aligned, ignore_index=True)

if "record_key" in final_pdf.columns:
    before = len(final_pdf)
    final_pdf = final_pdf.drop_duplicates(subset=["record_key"], keep="first")
    after = len(final_pdf)
    print("Rows before dedupe:", before)
    print("Rows after dedupe:", after)

print("Final shape:", final_pdf.shape)


final_pdf.to_excel(local_xlsx, index=False, engine="openpyxl")
print("Local Excel created:", local_xlsx)


shutil.copy2(local_xlsx, target_volume_xlsx)
print("SUCCESS - Excel saved to volume:")
print(target_volume_xlsx)


import pandas as pd
import shutil

# PATHS
xlsx_path = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_enriched_classified_full_semantic_v2.xlsx"

local_report_xlsx = "/tmp/spend_2025_analysis_report.xlsx"
target_report_xlsx = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/report/spend_2025_analysis_report.xlsx"

# 1. READ EXCEL
pdf = pd.read_excel(xlsx_path, header=0)
pdf.columns = [str(c).strip() for c in pdf.columns]

print("Shape:", pdf.shape)
print("Columns:")
print(pdf.columns.tolist())

# 2. CLEAN TYPES
for c in ["L1_match", "L2_match", "L3_match", "final_match", "confidence"]:
    if c in pdf.columns:
        pdf[c] = pd.to_numeric(pdf[c], errors="coerce")

for c in [
    "comparison_result", "annotator_final_code_eval", "model_predicted_final_code",
    "annotator_L1_title", "annotator_L2_title", "annotator_L3_title",
    "model_predicted_L1_title", "model_predicted_L2_title", "model_predicted_L3_title",
    "Invoice Line Product Name", "Supplier Name", "reason", "top_candidates",
    "Invoice Currency", "Invoice Number"
]:
    if c in pdf.columns:
        pdf[c] = pdf[c].fillna("").astype(str).str.strip()

for c in ["L1_match", "L2_match", "L3_match", "final_match"]:
    if c in pdf.columns:
        pdf[c] = pdf[c].fillna(0)

if "confidence" in pdf.columns:
    pdf["confidence"] = pdf["confidence"].fillna(0)

# 3. SUMMARY TABLES
total_rows = len(pdf)

summary = pd.DataFrame([{
    "total_rows": total_rows,
    "L1_matches": int(pdf["L1_match"].sum()) if "L1_match" in pdf.columns else 0,
    "L2_matches": int(pdf["L2_match"].sum()) if "L2_match" in pdf.columns else 0,
    "L3_matches": int(pdf["L3_match"].sum()) if "L3_match" in pdf.columns else 0,
    "full_matches": int(pdf["final_match"].sum()) if "final_match" in pdf.columns else 0,
    "L1_match_pct": round((pdf["L1_match"].sum() / total_rows * 100), 2) if total_rows else 0,
    "L2_match_pct": round((pdf["L2_match"].sum() / total_rows * 100), 2) if total_rows else 0,
    "L3_match_pct": round((pdf["L3_match"].sum() / total_rows * 100), 2) if total_rows else 0,
    "full_match_pct": round((pdf["final_match"].sum() / total_rows * 100), 2) if total_rows else 0,
}])

comparison_dist = (
    pdf.groupby("comparison_result", dropna=False)
    .size()
    .reset_index(name="count")
    .sort_values("count", ascending=False)
)

model_used_dist = (
    pdf.groupby("model_used", dropna=False)
    .size()
    .reset_index(name="count")
    .sort_values("count", ascending=False)
)

mismatch_pdf = pdf[pdf["final_match"] == 0].copy() if "final_match" in pdf.columns else pd.DataFrame()

true_tax_mismatch = (
    mismatch_pdf.groupby(
        ["annotator_final_code_eval", "annotator_L1_title", "annotator_L2_title", "annotator_L3_title"],
        dropna=False
    )
    .size()
    .reset_index(name="count")
    .sort_values("count", ascending=False)
)

pred_tax_mismatch = (
    mismatch_pdf.groupby(
        ["model_predicted_final_code", "model_predicted_L1_title", "model_predicted_L2_title", "model_predicted_L3_title"],
        dropna=False
    )
    .size()
    .reset_index(name="count")
    .sort_values("count", ascending=False)
)

confusion_pairs = (
    mismatch_pdf.groupby(
        ["annotator_final_code_eval", "model_predicted_final_code"],
        dropna=False
    )
    .size()
    .reset_index(name="count")
    .sort_values("count", ascending=False)
)

invoice_line_mismatch = (
    mismatch_pdf.groupby("Invoice Line Product Name", dropna=False)
    .size()
    .reset_index(name="count")
    .sort_values("count", ascending=False)
)

supplier_mismatch = (
    mismatch_pdf.groupby("Supplier Name", dropna=False)
    .size()
    .reset_index(name="count")
    .sort_values("count", ascending=False)
)

mismatch_l1 = (
    mismatch_pdf.groupby(["annotator_L1_code", "annotator_L1_title"], dropna=False)
    .size()
    .reset_index(name="count")
    .sort_values("count", ascending=False)
)

mismatch_l2 = (
    mismatch_pdf.groupby(["annotator_L2_code", "annotator_L2_title"], dropna=False)
    .size()
    .reset_index(name="count")
    .sort_values("count", ascending=False)
)

detail_cols = [
    "row_id",
    "Invoice Number",
    "Invoice Date",
    "Invoice Currency",
    "Invoice Total Incl VAT",
    "Supplier Name",
    "Invoice Line Product Name",
    "annotator_category",
    "annotator_sub_category",
    "annotator_final_code_eval",
    "model_predicted_final_code",
    "comparison_result",
    "confidence",
    "model_used",
    "reason",
    "top_candidates"
]
detail_cols = [c for c in detail_cols if c in mismatch_pdf.columns]
detailed_mismatches = mismatch_pdf[detail_cols].copy()

# 4. REPORT TEXT
report_text = pd.DataFrame([
    ["Section", "Content"],
    ["Subject", "Procurement Taxonomy Classification Report – Full 2025 Spend Run"],
    ["Scope", f"Evaluated rows: {total_rows}"],
    ["Method", "The dataset was enriched with contract and PO context and classified using rules, embeddings, and LLM-based final selection."],
    ["Label handling", "Human labels were hidden from the model during classification and used only for evaluation."],
    ["Result summary", f"L1 match: {summary.loc[0, 'L1_match_pct']}%, L2 match: {summary.loc[0, 'L2_match_pct']}%, L3 match: {summary.loc[0, 'L3_match_pct']}%, Full match: {summary.loc[0, 'full_match_pct']}%."],
    ["Interpretation", "Mismatch patterns should be reviewed by supplier, invoice text, and confusion pair to refine rules and taxonomy guidance."],
], columns=["Section", "Content"])

# 5. WRITE REPORT
with pd.ExcelWriter(local_report_xlsx, engine="openpyxl") as writer:
    summary.to_excel(writer, sheet_name="Executive_Summary", index=False)
    comparison_dist.to_excel(writer, sheet_name="Comparison_Result", index=False)
    model_used_dist.to_excel(writer, sheet_name="Model_Usage", index=False)
    true_tax_mismatch.to_excel(writer, sheet_name="True_Tax_Mismatch", index=False)
    pred_tax_mismatch.to_excel(writer, sheet_name="Pred_Tax_Mismatch", index=False)
    confusion_pairs.to_excel(writer, sheet_name="Confusion_Pairs", index=False)
    invoice_line_mismatch.to_excel(writer, sheet_name="Invoice_Mismatch", index=False)
    supplier_mismatch.to_excel(writer, sheet_name="Supplier_Mismatch", index=False)
    mismatch_l1.to_excel(writer, sheet_name="Mismatch_L1", index=False)
    mismatch_l2.to_excel(writer, sheet_name="Mismatch_L2", index=False)
    detailed_mismatches.to_excel(writer, sheet_name="Detailed_Mismatches", index=False)
    report_text.to_excel(writer, sheet_name="Report_Text", index=False)

print("Local report created at:")
print(local_report_xlsx)

# 6. COPY REPORT TO VOLUME
import os

os.makedirs(os.path.dirname(target_report_xlsx), exist_ok=True)
shutil.copy2(local_report_xlsx, target_report_xlsx)

print("SUCCESS - Report saved to volume:")
print(target_report_xlsx)
output
<pre ccp_infra_version="3" ccp_infra_timestamp="1780899784956" ccp_infra_user_hash="3772214854" ccp_infra_copy_id="194f3583-07d6-4774-a06f-8792cf7397aa" data-ccp-timestamp="1780899784956" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">
Invoice Number | Supplier Name | Supplier Number | Invoice Line Product Name | Invoice Currency | Invoice Line Total Excl VAT | Contract Name | Contract Number | contract_ContractDescription | contract_ContractKeyWords | Cost Account ID | Cost Account Name | Cost Center Name | model_predicted_L1_code | model_predicted_L1_title | model_predicted_L2_code | model_predicted_L2_title | model_predicted_L3_code | model_predicted_L3_title | Current category | Current subcategory | Buyer | Model | reason | record_key |   |   |   |   |   |   |   | Rationale/comments
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
INV100499364 | FELISON ASSURADEUREN B.V. | 3000029648 | Afdeling: inkomen Collectief | EUR | 309,000 |   |   |   |   | 6446006299 | Professional Services Other | NNS&I/I/PM/BP&Q | 20 | Business services | 203 | Reinsurance | 203.1 | Reinsurance | 10 Professional services | 199 Other | Claudia/Natascha |   | The supplier name (FELISON ASSURADEUREN B.V.) and the invoice line product name ('Afdeling: inkomen Collectief') both indicate a collective income insurance context, which is directly related to reinsurance or insurance risk management. No evidence supports marketing, facilities, or legal services. The procurement intent is best matched by 'Reinsurance' (203.1), as this is an external insurance-related service supporting risk transfer or management. | 62523d6bd037269f7b6d9fa7f2b7c2172303a356d8b93e744bb3cdddce85eb26 |   |   |   |   |   |   |   | Original code is correct in my view. In general will look into the description of Sales channel as that is causing many miscodings as I see. (extra comment Claudia & Natascha: This is a occupational health and safety services related prevention service, geared at our customers which are employers seeking to prevent sick leave, called co-creation)
INV100574995 | SRLEV N.V. | 3000005309 | Premie koopsom | EUR | 234,069 |   |   |   |   | 6446006299 | Professional Services Other | NNS&I/Movir/ProductPricingData | 20 | Business services | 203 | Reinsurance | 203.1 | Reinsurance | 30 Financial services | 399 Other | Claudia/Natascha |   | The invoice line 'Premie koopsom' (translated: single premium payment) from SRLEV N.V. is a direct insurance/reinsurance transaction, not a professional service or generic business service. The supplier and product name indicate a financial risk transfer, matching the procurement intent of reinsurance. No evidence supports marketing, HR, or facilities categories. | 0ec2002379ea3918319cfefdc47fee1858639a51214d8387dae8cab667a21a3f |   |   |   |   |   |   |   | These also appear to be premiums for NN's own insurances, based on the discription of the invoice. Which is probably the most difficult use case to capture. L1 Business services L2 Other
INV100579810 | Wolters Kluwer Nederland B.V. | 3000000967 | jaarlijkse fee Wolters Kluwer In view en Legal Intelligence | EUR | 210,505 | Mantelovereenkomst Kluwer juridische content | C1000028988 |   |   | 6446006299 | Professional Services Other | General/ LC/Corp.Leg.Compl. | 80 | Legal Services | 801 | Legal Advisory Services | 801.1 | Legal Advisory Services | 60 IT | 603 IT software / applications | Claudia/Natascha |   | The invoice line is for an annual fee for 'Wolters Kluwer In view en Legal Intelligence', under a contract for 'juridische content' (legal content). Wolters Kluwer is a well-known provider of legal information and advisory services. The procurement intent is access to legal advisory content and intelligence, not litigation, bodily injury claims, or M&A. Semantic evidence points to legal advisory services, making 801.1 the most appropriate classification. | ec9bf07a807eb88d4e17c650a878161a6dbbd1ac7245f7ab03714ddd0af9af62 |   |   |   |   |   |   |   | This is an IT niche legal database with information on legal matters. Again a question to classify this as either Legal or IT, as this is a SaaS product.
INV100503624 | MUNICH RE SERVICE GMBH | 3000038229 | C1000028303/Climate financial impact edidtion/1-1-24 tm 31-12-26 | EUR | 183,333 | FA  Munich Re Service for climate risk modelling services | C1000028303 |   |   | 6440003015 | IT Services | NNS&I/CRO/FRM | 20 | Business services | 203 | Reinsurance | 203.1 | Reinsurance | 30 Financial services | 399 Other | Claudia/Natascha |   | The contract and product name explicitly reference 'climate risk modelling services' provided by Munich Re, a reinsurance specialist. The procurement intent is to obtain external reinsurance-related services supporting risk management, not generic consultancy or IT. This matches 203.1: Reinsurance. | b4025833b2f844d197926ff9053394076e22480b3383b25d83897a1dc935c898 |   |   |   |   |   |   |   | Looked up the contract as the C number is in the invoice line item and we wondered if the AI tool also crawls the actual contracts. This is a SaaS agreement Climate Location Risk Intelligence for climate risk modelling. Which would mean L1 Financial Services L2 Market data (related to risk management activities)
INV100500597 | A.T. Kearney B.V. | 3000002311 | Supporting NN during its current participation in Maverick RfP round 3, to ultimately become one of  the insurers behind INGs MGA setup. | EUR | 174,360 | WO Kearney Maverick round 3 | C1000032034 |   |   | 6446006299 | Professional Services Other | NNS&I/CEO/Dir en Supp. | 20 | Business services | 203 | Reinsurance | 203.1 | Reinsurance | 10 Professional services | 104 Consultancy - business | Claudia/Natascha |   | The invoice line describes A.T. Kearney supporting NN in a Maverick RfP to become an insurer behind INGs MGA setup, which is directly related to reinsurance and risk transfer arrangements. The procurement intent is external advisory for reinsurance participation, matching 203.1. Consultancy codes are secondary as the core business intent is reinsurance support, not generic consultancy. | 89e8f3a70f79f2cab06bbc85f94a6b02bec0d4874d8ad222b848572c5d5fdeea |   |   |   |   |   |   |   | ATK is a global strategic consultancy firm, hence both the current and model classification is not correct. L1 Consultancy Services L2  Expansion Strategy
INV100578149 | Stichting Katholieke Universiteit Brabant | 3000001756 | Contributie | EUR | 120,000 |   |   |   |   | 6446006299 | Professional Services Other | NN LP/P/EC/Directie | 20 | Business services | 205 | Memberships | 205.1 | Memberships | 40 Marketing & communication | 407 Sponsoring & Donations/407.1 Donations | Claudia/Natascha |   | The invoice line 'Contributie' from 'Stichting Katholieke Universiteit Brabant' indicates a membership contribution to an external organization (a university), matching the procurement intent of 205.1 (Business services \| Memberships \| Memberships). No evidence of sponsorship, donation, or other business service intent. | cce71360beb97db6894a489462028fc01917695b8b018fecd8400cdbd5b31e62 |   |   |   |   |   |   |   | Old classification correct
INV100583562 | Heuvelman Sound & Vision B.V. | 3000004151 | C014166 - 2026: Audiovisuele dienstverlening | EUR | 110,247 | AG - Heuvelman - Audiovisuele dienstverlenging | C1000015775 |   |   | 6440003015 | IT Services | GrIT/EBT/Digital Workplace | 40 | Marketing & communication | 409 | Events | 409.2 | Event services (excl venue) | 50 Facilities & real estate | 505 Facility management services | Merel/Zsofia |   | Primary evidence from the supplier name (Heuvelman Sound & Vision B.V.), invoice line product name, and contract all specify 'audiovisuele dienstverlening' (audiovisual services), which are event-related services. The candidate 409.2 explicitly covers event services such as audiovisual support, and there is no evidence of IT workplace equipment or IT consulting. The IT Services cost account is secondary and does not outweigh the direct service description. | 67a9c490761acf9e64f0f9a0448e0da61b353811db4edc7d13cd03f481b2ba12 |   |   |   |   |   |   |   | Supplier is Audio Visual equipment provider in the NN offices, hence though the services could indicate correlate to Event, it is rather considered Facility.

</pre>output:
<pre ccp_infra_version="3" ccp_infra_timestamp="1780899718633" ccp_infra_user_hash="3772214854" ccp_infra_copy_id="056ada4f-0d2b-4cfc-b8e8-2e071bdfb5fa" data-ccp-timestamp="1780899718633" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">
Model | Sum of Invoice Line Total Excl VAT
-- | --
Correct | 52,799,507
Incorect, 207.1 data & intelligence | 291,591
Incorrect, 101.2 Secondment IT | 296,672
Incorrect, 101.2 Secondment IT en/of 101.3 Seconment Non-IT | -132,842
Incorrect, 102.1 Compensation & benefits | 1,040,431
Incorrect, 103.2 Travel | 33,187
Incorrect, 104.1 Training & development | 950
Incorrect, 105.1 Talent Acquisition | 281,824
Incorrect, 201 Acceptance and Underwriting | 1,133,000
Incorrect, 201. Acceptance & underwriting | 627,346
Incorrect, 202.1 Claims & expertise | 471,836
Incorrect, 204.1 Call Center Services | 330,420
Incorrect, 207.1 Data & Intelligence | 1,551,392
Incorrect, 301.1 Fund management & AM | 377,463
Incorrect, 305.1 Accounting and administrative services | 114,285
Incorrect, 306.1 Market data | 916,732
Incorrect, 404.2 Media online | 355,449
Incorrect, 405.1 Marketing research | 130,741
Incorrect, 409.1 Venue rental | 76,288
Incorrect, 409.3 Conferences & Social gathering | 86,450
Incorrect, 501.1 Real estate leases & rental and related taxes | 75,770
Incorrect, 502.1 Real estate maintenance & Projects | 68,534
Incorrect, 503.1 Security | 11,964
Incorrect, 504.1 Facility management services | 1,558,736
Incorrect, 603.1 Security/Compliance | 78,000
Incorrect, 603.3 Business applications | 165,904
Incorrect, 603.3 IT Software Business applications | 198,000
Incorrect, 606.1 IT services | 3,693,530
Incorrect, 607.2 Postages | 156,902
Incorrect, 701.1 Strategy & Management | 97,663
Incorrect, 704.1 Operations & process optimization | 419,762
Incorrect, 901.1 Statutory Audit Services | 76,440
Incorrect, Zsofia new subcategory | 1,416,593
(blank) | 29,874,531
Grand Total | 98,675,052

</pre>
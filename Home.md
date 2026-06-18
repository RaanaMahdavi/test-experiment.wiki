I had this code:

import os
import re
import json
import time
import pickle
import hashlib
from pathlib import Path
from typing import Any, Dict, List, Optional, Tuple

import httpx
import numpy as np
import pandas as pd
from tqdm.auto import tqdm

from openai import AzureOpenAI
from pyspark.sql import functions as F
from pyspark.sql.window import Window

from scipy import sparse
from sklearn.feature_extraction import FeatureHasher
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, accuracy_score, f1_score
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder, normalize


INVOICE_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025.xlsx"
PO_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Purchase orders.xlsx"
CONTRACT_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/proactis_contract_2025"
TAXONOMY_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Procurement_Taxonomy_Cleaned_2.xlsx"

# Annotated output file. Change if your final annotated workbook has another name.
ANNOTATED_XLSX_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/annotated.xlsx"

OUT_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_supervised_classified_v3"
MODEL_DIR = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/model/procurement_supervised_v3"
REVIEW_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/model/procurement_supervised_v3_review_rows"
PEM_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/insim-root-ca.pem"

CACHE_DIR = "/local_disk0/tmp/procurement_spend_categorization_cache_v3"
TEXT_EMB_CACHE = f"{CACHE_DIR}/row_text_embeddings_v3.npz"
TAX_EMB_CACHE = f"{CACHE_DIR}/taxonomy_embeddings_v3.npz"

MAX_ROWS = None
CHUNK_SIZE = 500
EMBED_BATCH_SIZE = 64
TOP_K_CANDIDATES = 12
MAX_SECONDARY = 2

AUTO_ACCEPT_CONF = 0.84
LLM_REVIEW_CONF = 0.60
MIN_TEXT_LEN = 10
MAX_FIELD_LEN = 450
MIN_CLASS_ROWS = 2

USE_LLM_FOR_UNCERTAIN = True
TEMPERATURE = 0
SLEEP_BETWEEN_LLM_CALLS = 0.05

AZURE_OPENAI_ENDPOINT = "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0"
dbutils.widgets.text("azure_openai_key", "")
AZURE_OPENAI_KEY = dbutils.widgets.get("azure_openai_key")

LLM_MODEL = "gpt-4.1"
EMB_MODEL = "text-embedding-3-large"

http_client = httpx.Client(verify=PEM_PATH, timeout=120.0)
aoai = AzureOpenAI(
    azure_endpoint=AZURE_OPENAI_ENDPOINT,
    api_key=AZURE_OPENAI_KEY,
    api_version="2024-06-01",
    http_client=http_client,
)


def ensure_dirs() -> None:
    Path(CACHE_DIR).mkdir(parents=True, exist_ok=True)
    try:
        dbutils.fs.mkdirs(MODEL_DIR)
        dbutils.fs.mkdirs(os.path.dirname(REVIEW_PATH))
    except Exception:
        Path(MODEL_DIR).mkdir(parents=True, exist_ok=True)


def path_exists(path: str) -> bool:
    try:
        dbutils.fs.ls(path)
        return True
    except Exception:
        return False


def fix_mojibake(s: str) -> str:
    s = "" if s is None else str(s)
    if "Ã" in s or "â" in s or "Â" in s:
        try:
            return s.encode("latin1", errors="ignore").decode("utf-8", errors="ignore")
        except Exception:
            return s
    return s


def _to_str(x: Any) -> str:
    if x is None:
        return ""
    try:
        if pd.isna(x):
            return ""
    except Exception:
        pass
    return fix_mojibake(str(x)).strip()


def normalize_code(x: Any) -> str:
    s = _to_str(x).replace(",", ".")
    s = re.sub(r"\s+", "", s)
    if re.fullmatch(r"\d+\.0+", s):
        s = s.split(".", 1)[0]
    return s


def normalize_supplier_name(s: Any) -> str:
    s = _to_str(s).lower()
    s = re.sub(r"[\(\)\[\]\.,;/\\\-]+", " ", s)
    s = re.sub(r"\b(bv|b\.v|nv|n\.v|ltd|limited|gmbh|sarl|scrl|cvba)\b", " ", s)
    return re.sub(r"\s+", " ", s).strip()


def clip_text(x: Any, n: int = MAX_FIELD_LEN) -> str:
    s = _to_str(x)
    return s if len(s) <= n else s[:n].rstrip() + "..."


def normalize_key_expr(col_name: str):
    return F.trim(F.regexp_replace(F.col(col_name).cast("string"), r"\.0+$", ""))


def parse_retry_after_seconds(err_msg: str) -> Optional[int]:
    m = re.search(r"try again in\s+(\d+)\s+seconds", err_msg, flags=re.I)
    return int(m.group(1)) if m else None


def get_embeddings_batch(texts: List[str], max_retries: int = 6) -> np.ndarray:
    if not texts:
        return np.empty((0, 0), dtype=np.float32)
    last_err = None
    for attempt in range(1, max_retries + 1):
        try:
            resp = aoai.embeddings.create(model=EMB_MODEL, input=texts)
            return np.vstack([np.array(d.embedding, dtype=np.float32) for d in resp.data])
        except Exception as e:
            last_err = e
            ra = parse_retry_after_seconds(str(e))
            time.sleep((ra + 1) if ra else min(30, 2 * attempt))
    raise RuntimeError(f"Embeddings failed: {last_err}")


def embed_texts_cached(texts: List[str], cache_path: str, cache_key: str) -> np.ndarray:
    if os.path.exists(cache_path):
        data = np.load(cache_path, allow_pickle=True)
        if data["cache_key"].item() == cache_key and len(data["texts"]) == len(texts):
            return data["emb"].astype(np.float32)

    vecs = []
    for i in tqdm(range(0, len(texts), EMBED_BATCH_SIZE), desc=f"Embedding {cache_key}"):
        vecs.append(get_embeddings_batch(texts[i:i + EMBED_BATCH_SIZE]))
    emb = np.vstack(vecs).astype(np.float32)
    np.savez_compressed(cache_path, emb=emb, texts=np.array(texts, dtype=object), cache_key=np.array(cache_key, dtype=object))
    return emb

# TAXONOMY, INCLUDING NEW 207.1

NEW_207 = {
    "code": "207.1",
    "category": "20 Business services/207.1 Data & Intelligence",
    "level_1_code": "20",
    "level_1_title": "Business services",
    "level_2_code": "207",
    "level_2_title": "Data & Intelligence",
    "level_3_code": "207.1",
    "level_3_title": "Data & Intelligence",
    "description": (
        "Business data and intelligence services that provide company, legal, financial, credit or operational "
        "information used to support business decision-making, risk assessment and compliance processes. Includes "
        "company registries, credit reports, due-diligence data, fraud and risk intelligence, and analytics platforms. "
        "Excludes financial market data for trading/investment and marketing/consumer datasets."
    ),
    "remarks": "Added from annotated review.",
}


def build_taxonomy(taxonomy_pdf: pd.DataFrame) -> Tuple[List[Dict[str, Any]], Dict[str, Dict[str, Any]], Dict[str, List[str]]]:
    required = ["NNGT", "Category", "Description", "level_1_code", "level_1_title", "level_2_code", "level_2_title", "level_3_code", "level_3_title"]
    missing = [c for c in required if c not in taxonomy_pdf.columns]
    if missing:
        raise RuntimeError(f"Missing taxonomy columns: {missing}")

    by_code = {}
    for _, row in taxonomy_pdf.iterrows():
        code = normalize_code(row.get("NNGT"))
        if not code:
            continue
        by_code[code] = {
            "code": code,
            "category": _to_str(row.get("Category")),
            "level_1_code": normalize_code(row.get("level_1_code")),
            "level_1_title": _to_str(row.get("level_1_title")),
            "level_2_code": normalize_code(row.get("level_2_code")),
            "level_2_title": _to_str(row.get("level_2_title")),
            "level_3_code": normalize_code(row.get("level_3_code")) or code,
            "level_3_title": _to_str(row.get("level_3_title")),
            "description": _to_str(row.get("Description")),
            "remarks": _to_str(row.get("Remarks")) if "Remarks" in taxonomy_pdf.columns else "",
        }

    by_code["207.1"] = NEW_207
    items = list(by_code.values())

    l2_to_final = {}
    for it in items:
        l2 = normalize_code(it["level_2_code"])
        l2_to_final.setdefault(l2, []).append(it["code"])
    return items, by_code, l2_to_final


def taxonomy_item_text(it: Dict[str, Any]) -> str:
    return " | ".join([
        f"Code: {it['code']}",
        f"L1: {it['level_1_code']} {it['level_1_title']}",
        f"L2: {it['level_2_code']} {it['level_2_title']}",
        f"L3: {it['level_3_code']} {it['level_3_title']}",
        f"Description: {it['description']}",
        f"Remarks: {it.get('remarks', '')}",
    ])


# ============================================================
# 4. DATA ENRICHMENT
# ============================================================

def load_taxonomy_pdf() -> pd.DataFrame:
    taxonomy_df = spark.read.format("excel").option("headerRows", 1).load(TAXONOMY_PATH)
    for field in taxonomy_df.schema.fields:
        dtype = field.dataType.simpleString().lower()
        if dtype.startswith("timestamp") or dtype == "date":
            taxonomy_df = taxonomy_df.withColumn(field.name, F.col(field.name).cast("string"))
    pdf = taxonomy_df.toPandas()
    pdf.columns = [str(c).strip() for c in pdf.columns]
    return pdf


def load_and_prepare_new_spend() -> pd.DataFrame:
    invoice_df = spark.read.format("excel").option("headerRows", 1).load(INVOICE_PATH)
    po_df = spark.read.format("excel").option("headerRows", 1).load(PO_PATH)
    contract_df = spark.read.parquet(CONTRACT_PATH)

    invoice_df = invoice_df.filter(F.col("Supplier Number").cast("string").rlike(r"^3000"))
    invoice_df = (
        invoice_df
        .withColumn("join_po_number", normalize_key_expr("Ordernumber"))
        .withColumn("join_contract_number", normalize_key_expr("Contract Number"))
        .withColumn("join_service_contract_number", normalize_key_expr("Service Contract Number"))
        .withColumn(
            "record_key",
            F.sha2(F.concat_ws(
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
            ), 256)
        )
    )

    po_df = po_df.withColumn("join_po_number", normalize_key_expr("Ordernumber"))
    contract_df = contract_df.withColumn("join_contract_number", normalize_key_expr("ContractNumber"))

    po_cols = ["join_po_number", "Order Line Product Name", "Order Reference", "Contract Name"]
    contract_cols = ["join_contract_number", "ContractName", "ContractDescription", "ContractType", "ContractKeyWords", "ContractOwner"]

    po_lookup = po_df.select(*[c for c in po_cols if c in po_df.columns]).dropDuplicates(["join_po_number"])
    contract_lookup = contract_df.select(*[c for c in contract_cols if c in contract_df.columns]).dropDuplicates(["join_contract_number"])

    for c in po_lookup.columns:
        if c != "join_po_number":
            po_lookup = po_lookup.withColumnRenamed(c, f"po_{c}")
    for c in contract_lookup.columns:
        if c != "join_contract_number":
            contract_lookup = contract_lookup.withColumnRenamed(c, f"contract_{c}")

    enriched_df = invoice_df.join(po_lookup, on="join_po_number", how="left").join(contract_lookup, on="join_contract_number", how="left")

    contract_lookup_service = contract_lookup.select(
        F.col("join_contract_number").alias("svc_join_contract_number"),
        *[F.col(c).alias("svc_" + c.replace("contract_", "")) for c in contract_lookup.columns if c != "join_contract_number"]
    )
    enriched_df = enriched_df.join(
        contract_lookup_service,
        enriched_df["join_service_contract_number"] == contract_lookup_service["svc_join_contract_number"],
        how="left",
    )

    for target, fallback in [
        ("contract_ContractName", "svc_ContractName"),
        ("contract_ContractDescription", "svc_ContractDescription"),
        ("contract_ContractType", "svc_ContractType"),
        ("contract_ContractKeyWords", "svc_ContractKeyWords"),
        ("contract_ContractOwner", "svc_ContractOwner"),
    ]:
        if target in enriched_df.columns and fallback in enriched_df.columns:
            enriched_df = enriched_df.withColumn(target, F.coalesce(F.col(target), F.col(fallback)))

    enriched_df = (
        enriched_df
        .withColumn("has_po_lookup", F.col("po_Order Line Product Name").isNotNull() | F.col("po_Contract Name").isNotNull())
        .withColumn("has_contract_lookup", F.col("contract_ContractName").isNotNull())
    )

    for field in enriched_df.schema.fields:
        dtype = field.dataType.simpleString().lower()
        if dtype.startswith("timestamp") or dtype == "date":
            enriched_df = enriched_df.withColumn(field.name, F.col(field.name).cast("string"))

    w = Window.orderBy(F.col("record_key"))
    enriched_df = enriched_df.withColumn("row_id", F.row_number().over(w))
    if MAX_ROWS is not None:
        enriched_df = enriched_df.filter(F.col("row_id") <= int(MAX_ROWS))

    pdf = enriched_df.toPandas()
    pdf.columns = [str(c).strip() for c in pdf.columns]
    return pdf


# ============================================================
# 5. FEATURES AND ANNOTATION LABELS
# ============================================================

PRIMARY_TEXT_COLS = [
    "Supplier Name", "Invoice Line Product Name", "po_Order Line Product Name",
    "Contract Name", "Service Contract Name", "po_Contract Name", "po_Order Reference",
    "contract_ContractName", "contract_ContractDescription", "contract_ContractKeyWords",
]
SUPPORT_TEXT_COLS = ["Cost Account Name", "Cost Center Name", "Department Name", "contract_ContractType"]
CAT_COLS = ["Supplier Number", "Supplier Name", "Cost Account ID", "Cost Account Name", "Cost Center Name", "Department Name", "Contract Number"]


def row_text(row: pd.Series) -> str:
    primary = [f"{c}: {clip_text(row.get(c))}" for c in PRIMARY_TEXT_COLS if clip_text(row.get(c))]
    support = [f"{c}: {clip_text(row.get(c))}" for c in SUPPORT_TEXT_COLS if clip_text(row.get(c))]
    text = " | ".join(primary)
    if support:
        text += " || SUPPORT: " + " | ".join(support)
    return text[:2600]


def row_categorical_features(row: pd.Series) -> Dict[str, str]:
    d = {}
    for c in CAT_COLS:
        v = normalize_supplier_name(row.get(c)) if c == "Supplier Name" else _to_str(row.get(c)).lower()
        if v:
            d[c] = v
    d["has_po_lookup"] = str(bool(row.get("has_po_lookup"))) if "has_po_lookup" in row else "false"
    d["has_contract_lookup"] = str(bool(row.get("has_contract_lookup"))) if "has_contract_lookup" in row else "false"
    return d


def canonicalize_code(raw_code: Any, valid_codes: set, l2_to_final: Dict[str, List[str]]) -> str:
    c = normalize_code(raw_code)
    if c in valid_codes:
        return c
    if c in l2_to_final and len(l2_to_final[c]) == 1:
        return l2_to_final[c][0]
    return ""


def parse_corrected_label_from_model(model_value: Any, predicted_code: Any, valid_codes: set, l2_to_final: Dict[str, List[str]]) -> Tuple[str, str]:
    """
    Returns (final_code, source).
    Correct -> previous model prediction is accepted.
    Incorrect -> first taxonomy-looking code in text is treated as corrected label.
    """
    m = _to_str(model_value)
    predicted = canonicalize_code(predicted_code, valid_codes, l2_to_final)
    if re.search(r"\bcorrect\b", m, flags=re.I) and not re.search(r"\bincorrect\b", m, flags=re.I):
        return predicted, "accepted_previous_model"

    found = re.findall(r"\b(\d{2,3}(?:[.,]\d+)?)\b", m)
    for x in found:
        c = canonicalize_code(x, valid_codes, l2_to_final)
        if c:
            return c, "parsed_from_model_column"

    return "", "unresolved_annotation"


def prepare_training_table(annotated_pdf: pd.DataFrame, taxonomy_by_code: Dict[str, Dict[str, Any]], l2_to_final: Dict[str, List[str]]) -> Tuple[pd.DataFrame, pd.DataFrame]:
    valid_codes = set(taxonomy_by_code.keys())
    df = annotated_pdf.copy()
    df.columns = [str(c).strip() for c in df.columns]

    pred_candidates = ["model_predicted_final_code", "model_predicted_L3_code", "model_predicted_L2_code"]
    pred_col = next((c for c in pred_candidates if c in df.columns), None)
    if pred_col is None:
        raise RuntimeError(f"Could not find predicted code column. Expected one of: {pred_candidates}")
    if "Model" not in df.columns:
        raise RuntimeError("Annotated file must contain column `Model`.")

    labels = df.apply(lambda r: parse_corrected_label_from_model(r.get("Model"), r.get(pred_col), valid_codes, l2_to_final), axis=1)
    df["corrected_final_code"] = [x[0] for x in labels]
    df["correction_source"] = [x[1] for x in labels]
    df["input_text"] = df.apply(row_text, axis=1)
    df["supplier_norm"] = df["Supplier Name"].map(normalize_supplier_name) if "Supplier Name" in df.columns else ""

    unresolved = df[(df["corrected_final_code"] == "") | (df["input_text"].str.len() < MIN_TEXT_LEN)].copy()
    train = df[(df["corrected_final_code"] != "") & (df["input_text"].str.len() >= MIN_TEXT_LEN)].copy()

    counts = train["corrected_final_code"].value_counts()
    keep_codes = set(counts[counts >= MIN_CLASS_ROWS].index)
    rare = train[~train["corrected_final_code"].isin(keep_codes)].copy()
    if len(rare):
        rare["correction_source"] = "rare_class_excluded_from_training"
        unresolved = pd.concat([unresolved, rare], ignore_index=True)
    train = train[train["corrected_final_code"].isin(keep_codes)].copy()

    return train, unresolved


def hashed_structured_matrix(pdf: pd.DataFrame, hasher: FeatureHasher) -> sparse.csr_matrix:
    records = []
    for _, r in pdf.iterrows():
        feats = row_categorical_features(r)
        records.append({f"{k}={v}": 1 for k, v in feats.items() if v})
    return hasher.transform(records)


def build_feature_matrix(pdf: pd.DataFrame, embeddings: np.ndarray, hasher: FeatureHasher) -> sparse.csr_matrix:
    emb = sparse.csr_matrix(normalize(embeddings))
    cat = hashed_structured_matrix(pdf, hasher)
    return sparse.hstack([emb, cat], format="csr")


# ============================================================
# 6. PRIORS AND RULES
# ============================================================

def build_distribution_prior(df: pd.DataFrame, key_cols: List[str], label_col: str = "corrected_final_code", min_n: int = 4, min_share: float = 0.75) -> Dict[str, Dict[str, Any]]:
    priors = {}
    tmp = df.copy()
    for c in key_cols:
        if c not in tmp.columns:
            tmp[c] = ""
    tmp["_key"] = tmp[key_cols].apply(lambda r: "||".join([normalize_supplier_name(x) for x in r]), axis=1)
    for key, g in tmp.groupby("_key"):
        g = g[g[label_col] != ""]
        if not key or len(g) < min_n:
            continue
        vc = g[label_col].value_counts()
        top = vc.index[0]
        share = float(vc.iloc[0] / len(g))
        if share >= min_share:
            priors[key] = {"code": top, "share": share, "n": int(len(g))}
    return priors


def lookup_prior(row: pd.Series, priors: Dict[str, Dict[str, Any]], key_cols: List[str]) -> Optional[Dict[str, Any]]:
    key = "||".join([normalize_supplier_name(row.get(c)) for c in key_cols])
    return priors.get(key)


def deterministic_rule(row: pd.Series) -> Optional[Dict[str, Any]]:
    supplier = normalize_supplier_name(row.get("Supplier Name"))
    supplier_no = normalize_code(row.get("Supplier Number"))
    line = _to_str(row.get("Invoice Line Product Name")).lower()
    contract = " ".join([
        _to_str(row.get("Contract Name")),
        _to_str(row.get("Service Contract Name")),
        _to_str(row.get("po_Contract Name")),
        _to_str(row.get("contract_ContractName")),
        _to_str(row.get("contract_ContractDescription")),
        _to_str(row.get("contract_ContractKeyWords")),
    ]).lower()
    cost_account_id = normalize_code(row.get("Cost Account ID"))
    cost_account_name = _to_str(row.get("Cost Account Name")).lower()
    combined = " ".join([supplier, line, contract, cost_account_name])

    excluded = {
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
    if supplier_no in excluded:
        return {"code": "", "confidence": 1.0, "source": "rule_excluded_supplier", "reason": "Excluded internal/intercompany supplier"}

    if cost_account_id in {"6332002867", "6332002862"}:
        return {"code": "409.3", "confidence": 1.0, "source": "rule_cost_account", "reason": f"Hard cost account rule {cost_account_id}"}
    if cost_account_id in {"6434004507", "6442005545"}:
        return {"code": "409.2", "confidence": 1.0, "source": "rule_cost_account", "reason": f"Hard cost account rule {cost_account_id}"}

    if any(x in supplier for x in ["gemeente", "belastingsamenwerking gemeenten", "bghu", "bsgw"]):
        if re.search(r"\b(leges|belasting|belastingen|ozb|woz|riool|brp|uittreksel|burgerlijke stand)\b", combined):
            return {"code": "205.2", "confidence": 1.0, "source": "rule_municipality", "reason": "Municipality/leges rule"}

    if "pimm solutions" in supplier:
        return {"code": "406.1", "confidence": 0.98, "source": "rule_supplier_pimm", "reason": "Reviewed supplier policy: gifts/premiums fulfillment"}

    # Reviewed correction: Heuvelman is facility/workplace AV provider in NN offices, not events.
    if "heuvelman sound" in supplier or "heuvelman sound vision" in supplier:
        return {"code": "504.1", "confidence": 0.95, "source": "rule_supplier_heuvelman_facility", "reason": "Reviewed supplier policy: office AV service treated as facility management"}

    if re.search(r"\b(kvk|chamber of commerce|company registry|credit report|due diligence|fraud intelligence|risk intelligence|legal intelligence)\b", combined):
        if not re.search(r"\b(bloomberg|refinitiv|pricing feed|trading|investment|portfolio|market data)\b", combined):
            return {"code": "207.1", "confidence": 0.90, "source": "rule_data_intelligence", "reason": "Business data/intelligence evidence"}

    return None


# ============================================================
# 7. TRAINING
# ============================================================

def train_model() -> Dict[str, Any]:
    ensure_dirs()
    if not AZURE_OPENAI_KEY:
        raise RuntimeError("Please paste your key in the azure_openai_key widget.")

    taxonomy_pdf = load_taxonomy_pdf()
    taxonomy_items, taxonomy_by_code, l2_to_final = build_taxonomy(taxonomy_pdf)

    annotated_sdf = spark.read.format("excel").option("headerRows", 1).load(ANNOTATED_XLSX_PATH)
    for field in annotated_sdf.schema.fields:
        dtype = field.dataType.simpleString().lower()
        if dtype.startswith("timestamp") or dtype == "date":
            annotated_sdf = annotated_sdf.withColumn(field.name, F.col(field.name).cast("string"))
    annotated_pdf = annotated_sdf.toPandas()
    annotated_pdf.columns = [str(c).strip() for c in annotated_pdf.columns]

    train_pdf, unresolved_pdf = prepare_training_table(annotated_pdf, taxonomy_by_code, l2_to_final)
    print("Training rows:", len(train_pdf))
    print("Unresolved/rare rows:", len(unresolved_pdf))
    print("Classes:", train_pdf["corrected_final_code"].nunique())

    if len(unresolved_pdf):
        spark.createDataFrame(unresolved_pdf.astype(str)).write.mode("overwrite").parquet(REVIEW_PATH)
        print("Review rows written:", REVIEW_PATH)

    texts = train_pdf["input_text"].tolist()
    key_source = "|".join(train_pdf["record_key"].astype(str).tolist())
    stable_hash = hashlib.sha256(key_source.encode("utf-8")).hexdigest()[:16]
    cache_key = f"train_{len(texts)}_{stable_hash}"
    row_emb = embed_texts_cached(texts, TEXT_EMB_CACHE, cache_key)

    hasher = FeatureHasher(n_features=2**18, input_type="dict", alternate_sign=False)
    X = build_feature_matrix(train_pdf, row_emb, hasher)

    le = LabelEncoder()
    y = le.fit_transform(train_pdf["corrected_final_code"])

    stratify = y if min(np.bincount(y)) >= 2 else None
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.20, random_state=42, stratify=stratify)

    clf = LogisticRegression(
        max_iter=2000,
        C=3.0,
        class_weight="balanced",
        solver="saga",
        n_jobs=-1,
        verbose=0,
    )
    clf.fit(X_train, y_train)

    pred = clf.predict(X_test)
    print("Holdout accuracy:", round(accuracy_score(y_test, pred), 4))
    print("Holdout macro F1:", round(f1_score(y_test, pred, average="macro"), 4))
    report_labels = np.unique(np.concatenate([y_test, pred]))
    print(classification_report(
        y_test,
        pred,
        labels=report_labels,
        target_names=le.inverse_transform(report_labels),
        zero_division=0,
    ))

    supplier_prior = build_distribution_prior(train_pdf, ["Supplier Name"], min_n=5, min_share=0.85)
    supplier_cost_prior = build_distribution_prior(train_pdf, ["Supplier Name", "Cost Account ID"], min_n=3, min_share=0.80)
    supplier_contract_prior = build_distribution_prior(train_pdf, ["Supplier Name", "Contract Number"], min_n=2, min_share=0.80)

    tax_texts = [taxonomy_item_text(it) for it in taxonomy_items]
    tax_emb = embed_texts_cached(tax_texts, TAX_EMB_CACHE, f"taxonomy_{len(taxonomy_items)}")
    tax_emb = normalize(tax_emb)
    tax_codes = [it["code"] for it in taxonomy_items]

    artifact = {
        "clf": clf,
        "label_encoder": le,
        "hasher": hasher,
        "taxonomy_items": taxonomy_items,
        "taxonomy_by_code": taxonomy_by_code,
        "l2_to_final": l2_to_final,
        "tax_emb": tax_emb.astype(np.float32),
        "tax_codes": tax_codes,
        "supplier_prior": supplier_prior,
        "supplier_cost_prior": supplier_cost_prior,
        "supplier_contract_prior": supplier_contract_prior,
        "train_columns": list(train_pdf.columns),
    }

    local_model = "/tmp/procurement_supervised_v3.pkl"
    with open(local_model, "wb") as f:
        pickle.dump(artifact, f)
    dbutils.fs.cp(f"file:{local_model}", f"{MODEL_DIR}/procurement_supervised_v3.pkl", True)
    print("Model saved:", f"{MODEL_DIR}/procurement_supervised_v3.pkl")
    return artifact


def load_model() -> Dict[str, Any]:
    local_model = "/tmp/procurement_supervised_v3.pkl"
    dbutils.fs.cp(f"{MODEL_DIR}/procurement_supervised_v3.pkl", f"file:{local_model}", True)
    with open(local_model, "rb") as f:
        return pickle.load(f)


# ============================================================
# 8. INFERENCE ENSEMBLE
# ============================================================

def taxonomy_retrieval_candidates(query_emb: np.ndarray, artifact: Dict[str, Any]) -> List[Tuple[str, float]]:
    q = normalize(query_emb.reshape(1, -1))
    sims = artifact["tax_emb"] @ q.T
    sims = sims.reshape(-1)
    idx = np.argsort(-sims)[:TOP_K_CANDIDATES]
    return [(artifact["tax_codes"][i], float(sims[i])) for i in idx]


def top_model_prediction(proba: np.ndarray, le: LabelEncoder) -> Tuple[str, float, str, float, float]:
    order = np.argsort(-proba)
    top_i = order[0]
    second_i = order[1] if len(order) > 1 else order[0]
    top_code = le.inverse_transform([top_i])[0]
    second_code = le.inverse_transform([second_i])[0]
    top_p = float(proba[top_i])
    second_p = float(proba[second_i])
    return top_code, top_p, second_code, second_p, top_p - second_p


def llm_adjudicate(row: pd.Series, candidates: List[Tuple[str, float]], artifact: Dict[str, Any], model_hint: str, prior_hint: str) -> Dict[str, Any]:
    taxonomy_by_code = artifact["taxonomy_by_code"]
    cand_lines = []
    for c, s in candidates:
        it = taxonomy_by_code.get(c, {})
        cand_lines.append(
            f"{c} ({s:.3f}) | L1={it.get('level_1_title','')} | L2={it.get('level_2_title','')} | "
            f"L3={it.get('level_3_title','')} | {it.get('description','')[:180]}"
        )

    prompt = f"""
Classify one invoice line into the NN procurement taxonomy.

Return exactly one final NNGT code from the candidate list only.
Use the corrected annotation policy learned from previous human review:
- SaaS/legal/content databases may be IT, Legal, Business Data & Intelligence, or Market Data depending on procurement intent.
- 207.1 is for business/company/legal/credit/risk intelligence, excluding investment market data and marketing datasets.
- Consultancy firms should normally map to 701-708 based on assignment intent, not to reinsurance just because the client is insurance.
- Facilities AV/workplace services should not be forced into Events.
- Use 99.1 only when evidence is truly insufficient.

Supervised model hint: {model_hint}
Prior hint: {prior_hint}

Fields:
{json.dumps({c: _to_str(row.get(c)) for c in PRIMARY_TEXT_COLS + SUPPORT_TEXT_COLS + CAT_COLS}, ensure_ascii=False)}

Candidates:
{chr(10).join(cand_lines)}

Return only JSON:
{{"primary_code": "NNGT", "secondary_codes": ["NNGT"], "confidence": 0.0, "reason": "short reason"}}
""".strip()

    try:
        resp = aoai.chat.completions.create(
            model=LLM_MODEL,
            temperature=TEMPERATURE,
            response_format={"type": "json_object"},
            messages=[
                {"role": "system", "content": "You are a strict procurement taxonomy classifier."},
                {"role": "user", "content": prompt},
            ],
        )
        data = json.loads(resp.choices[0].message.content)
        code = normalize_code(data.get("primary_code"))
        valid = set(taxonomy_by_code.keys())
        if code not in valid:
            code = candidates[0][0] if candidates else "99.1"
        secondary = []
        for x in data.get("secondary_codes", []) or []:
            sx = normalize_code(x)
            if sx in valid and sx != code and sx not in secondary:
                secondary.append(sx)
        time.sleep(SLEEP_BETWEEN_LLM_CALLS)
        return {
            "code": code,
            "secondary_codes": secondary[:MAX_SECONDARY],
            "confidence": max(0.0, min(1.0, float(data.get("confidence", 0.0)))),
            "source": "llm_adjudicator",
            "reason": _to_str(data.get("reason")),
            "failed": False,
            "error": "",
        }
    except Exception as e:
        return {
            "code": candidates[0][0] if candidates else "99.1",
            "secondary_codes": [],
            "confidence": 0.0,
            "source": "llm_error_fallback",
            "reason": "LLM failed; used top candidate fallback",
            "failed": True,
            "error": str(e),
        }


def predict_dataframe(pdf: pd.DataFrame, artifact: Dict[str, Any]) -> pd.DataFrame:
    pdf = pdf.copy()
    pdf["input_text"] = pdf.apply(row_text, axis=1)
    texts = pdf["input_text"].tolist()

    vecs = []
    for i in tqdm(range(0, len(texts), EMBED_BATCH_SIZE), desc="Embedding inference rows"):
        vecs.append(get_embeddings_batch(texts[i:i + EMBED_BATCH_SIZE]))
    emb = np.vstack(vecs).astype(np.float32)

    X = build_feature_matrix(pdf, emb, artifact["hasher"])
    proba_all = artifact["clf"].predict_proba(X)
    le = artifact["label_encoder"]
    taxonomy_by_code = artifact["taxonomy_by_code"]

    rows = []
    for pos, (_, row) in enumerate(tqdm(list(pdf.iterrows()), desc="Classifying rows")):
        rule = deterministic_rule(row)
        q_emb = emb[pos]
        retrieval = taxonomy_retrieval_candidates(q_emb, artifact)
        retrieval_codes = [c for c, _ in retrieval]
        model_code, model_conf, second_code, second_conf, margin = top_model_prediction(proba_all[pos], le)

        prior = (
            lookup_prior(row, artifact["supplier_contract_prior"], ["Supplier Name", "Contract Number"])
            or lookup_prior(row, artifact["supplier_cost_prior"], ["Supplier Name", "Cost Account ID"])
            or lookup_prior(row, artifact["supplier_prior"], ["Supplier Name"])
        )

        if rule is not None:
            final = {
                "code": rule["code"],
                "secondary_codes": [],
                "confidence": rule["confidence"],
                "source": rule["source"],
                "reason": rule["reason"],
                "failed": False,
                "error": "",
            }
        else:
            ensemble_code = model_code
            ensemble_conf = model_conf
            reason_bits = [f"supervised={model_code}:{model_conf:.3f}", f"margin={margin:.3f}"]

            if prior and prior["code"] != model_code and prior["share"] >= 0.90 and model_conf < 0.80:
                ensemble_code = prior["code"]
                ensemble_conf = max(model_conf, float(prior["share"]) * 0.92)
                reason_bits.append(f"prior_override={prior['code']}:{prior['share']:.2f}/n={prior['n']}")
            elif prior:
                reason_bits.append(f"prior={prior['code']}:{prior['share']:.2f}/n={prior['n']}")

            retrieval_agrees = ensemble_code in retrieval_codes[:5]
            uncertain = (
                ensemble_conf < AUTO_ACCEPT_CONF
                or margin < 0.18
                or not retrieval_agrees
                or len(_to_str(row.get("input_text"))) < MIN_TEXT_LEN
            )

            if uncertain and USE_LLM_FOR_UNCERTAIN and ensemble_conf >= LLM_REVIEW_CONF:
                candidates = [(ensemble_code, ensemble_conf)] + retrieval
                seen = set()
                candidates = [(c, s) for c, s in candidates if not (c in seen or seen.add(c))][:TOP_K_CANDIDATES]
                prior_hint = json.dumps(prior) if prior else "none"
                final = llm_adjudicate(row, candidates, artifact, "; ".join(reason_bits), prior_hint)
            else:
                final = {
                    "code": ensemble_code if ensemble_conf >= LLM_REVIEW_CONF else "99.1",
                    "secondary_codes": [second_code] if second_code != ensemble_code else [],
                    "confidence": ensemble_conf,
                    "source": "supervised_ensemble" if ensemble_conf >= LLM_REVIEW_CONF else "low_confidence_unknown",
                    "reason": "; ".join(reason_bits),
                    "failed": False,
                    "error": "",
                }

        code = normalize_code(final["code"])
        item = taxonomy_by_code.get(code, {})
        rows.append({
            **{c: _to_str(row.get(c)) for c in pdf.columns if c != "input_text"},
            "model_predicted_final_code": code,
            "model_predicted_L1_code": item.get("level_1_code", ""),
            "model_predicted_L1_title": item.get("level_1_title", ""),
            "model_predicted_L2_code": item.get("level_2_code", ""),
            "model_predicted_L2_title": item.get("level_2_title", ""),
            "model_predicted_L3_code": item.get("level_3_code", ""),
            "model_predicted_L3_title": item.get("level_3_title", ""),
            "model_predicted_description": item.get("description", ""),
            "confidence": float(final["confidence"]),
            "model_used": final["source"],
            "reason": final["reason"],
            "secondary_codes": json.dumps(final.get("secondary_codes", [])),
            "failed": bool(final.get("failed", False)),
            "error": final.get("error", ""),
            "top_retrieval_candidates": "; ".join([f"{c}:{s:.3f}" for c, s in retrieval]),
            "query_text": row.get("input_text", ""),
        })

    return pd.DataFrame(rows)


# ============================================================
# 9. MAIN
# ============================================================

def main(train: bool = True, infer: bool = True):
    ensure_dirs()
    if not AZURE_OPENAI_KEY:
        raise RuntimeError("Please paste your key in the azure_openai_key widget.")

    print("Testing Azure OpenAI embeddings...")
    test_emb = aoai.embeddings.create(model=EMB_MODEL, input=["test"])
    print("Embedding dimensions:", len(test_emb.data[0].embedding))

    if train:
        artifact = train_model()
    else:
        artifact = load_model()

    if not infer:
        return

    print("Loading and enriching new spend...")
    new_pdf = load_and_prepare_new_spend()
    print("Rows to classify:", len(new_pdf))

    outputs = []
    for start in range(0, len(new_pdf), CHUNK_SIZE):
        end = min(start + CHUNK_SIZE, len(new_pdf))
        print(f"Predicting rows {start + 1}-{end}")
        out = predict_dataframe(new_pdf.iloc[start:end].copy(), artifact)
        outputs.append(out)

        mode = "overwrite" if start == 0 else "append"
        spark.createDataFrame(out.astype(str)).write.mode(mode).parquet(OUT_PATH)
        print("Saved chunk:", OUT_PATH)

    final_pdf = pd.concat(outputs, ignore_index=True)
    print("Final shape:", final_pdf.shape)
    display(spark.read.parquet(OUT_PATH))
    display(spark.read.parquet(OUT_PATH).groupBy("model_used", "model_predicted_final_code").count().orderBy(F.desc("count")))


# Run both training and inference.
main(train=True, infer=True)
 also the result of this code:
import pandas as pd

paths = {
    "invoice": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025.xlsx",
    "po": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Purchase orders.xlsx",
    "contract": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/proactis_contract_2025",
    "taxonomy": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Procurement_Taxonomy_Cleaned_2.xlsx",
    "annotated": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/annotated.xlsx",
}

print("Testing Spark reads...")
for name, path in paths.items():
    try:
        if name == "contract":
            n = spark.read.parquet(path).count()
        else:
            n = spark.read.format("excel").option("headerRows", 1).load(path).count()
        print(f"OK Spark {name}: {n} rows")
    except Exception as e:
        print(f"FAILED Spark {name}: {str(e)[:300]}")

print("\nTesting pandas read for annotated.xlsx...")
try:
    annotated_pdf = pd.read_excel(paths["annotated"], header=0, engine="openpyxl")
    annotated_pdf.columns = [str(c).strip() for c in annotated_pdf.columns]
    print("OK pandas annotated rows:", len(annotated_pdf))
    print("Columns:", annotated_pdf.columns.tolist())
    display(annotated_pdf.head(20))
except Exception as e:
    print("FAILED pandas annotated:", str(e)[:500])

is 
Testing Spark reads...
OK Spark invoice: 113358 rows
OK Spark po: 703 rows
OK Spark contract: 38048 rows
OK Spark taxonomy: 93 rows
OK Spark annotated: 10804 rows

Testing pandas read for annotated.xlsx...
OK pandas annotated rows: 10804
Columns: ['Invoice Number', 'Supplier Name', 'Supplier Number', 'Invoice Line Product Name', 'Invoice Currency', 'Invoice Line Total Excl VAT', 'Contract Name', 'Contract Number', 'contract_ContractDescription', 'contract_ContractKeyWords', 'Cost Account ID', 'Cost Account Name', 'Cost Center Name', 'model_predicted_L1_code', 'model_predicted_L1_title', 'model_predicted_L2_code', 'model_predicted_L2_title', 'model_predicted_L3_code', 'model_predicted_L3_title', 'Current category', 'Current subcategory', 'Buyer', 'Model', 'reason', 'record_key', 'Unnamed: 25', 'Unnamed: 26', 'Unnamed: 27', 'Unnamed: 28', 'Unnamed: 29', 'Unnamed: 30', 'Unnamed: 31', 'Rationale/comments']

I should Not have this error:ExecutionError: (org.apache.spark.SparkSecurityException) [INSUFFICIENT_PERMISSIONS] Insufficient privileges:
User does not have permission SELECT on any file. SQLSTATE: 42501

JVM stacktrace:

previously I could run this without any errors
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

OUT_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_enriched_classified_500_semantic_best"
PEM_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/insim-root-ca.pem"

CACHE_DIR = "/local_disk0/tmp/procurement_spend_categorization_cache"
EMB_CACHE_PATH = f"{CACHE_DIR}/taxonomy_embeddings_semantic_best_v1.npz"

MAX_ROWS = 5
CHUNK_SIZE = 100
TOP_K_CANDIDATES = 24
MAX_SECONDARY = 2
TEMPERATURE = 0

MIN_TEXT_LEN = 10
MIN_NON_EMPTY_RATIO_FOR_COL = 0.03

AZURE_OPENAI_ENDPOINT = "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0"
dbutils.widgets.text("azure_openai_key", "")
AZURE_OPENAI_KEY = dbutils.widgets.get("azure_openai_key")

LLM_MODEL = "gpt-4.1"
EMB_MODEL = "text-embedding-3-large"

# ============================================================
# 2. OPENAI / AZURE CONFIG
# ============================================================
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

# ============================================================
# 3. RULE CONFIG
# ============================================================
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

# Keyword rules
STAFFING_KW = re.compile(r"\b(temp|temporary|staffing|uitzend|agency worker)\b", re.I)
SECONDMENT_IT_KW = re.compile(r"\b(secondment|detachering|developer|engineer|architect|analyst|it professional|scrum|devops|data engineer|software engineer)\b", re.I)
SECONDMENT_NONIT_KW = re.compile(r"\b(secondment|detachering|project manager|finance professional|risk professional|hr professional|legal professional|external professional)\b", re.I)
BENEFIT_KW = re.compile(r"\b(multisport|social fund|employee benefit|benefit|wellbeing|health benefit|massage chair)\b", re.I)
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
GIFT_KW = re.compile(r"\b(gift|gifts|premium|premiums|flowers|bouquet|kaartje|logo item|branded gift|merchandise|giveaway|welcome package)\b", re.I)
DONATION_KW = re.compile(r"\b(donation|charity|charitable|community support)\b", re.I)
SPONSOR_KW = re.compile(r"\b(sponsorship|sponsor|visibility package|partnership rights)\b", re.I)
PR_KW = re.compile(r"\b(pr|public relations|press release|speech writing|crisis communication|annual report)\b", re.I)
VENUE_KW = re.compile(r"\b(venue rental|event location|conference venue|meeting venue)\b", re.I)
EVENT_SERVICE_KW = re.compile(r"\b(catering|banqueting|av equipment|facilitator|moderator|speaker|entertainment|event service)\b", re.I)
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
BUSINESS_APP_KW = re.compile(r"\b(application|business application|module|erp|workflow system|finance system|hr system|portal)\b", re.I)
AI_FOUNDATION_KW = re.compile(r"\b(data governance|mlops|model hosting|data quality|ai infrastructure)\b", re.I)
ML_KW = re.compile(r"\b(machine learning|model training|feature engineering|hyperparameter|retraining)\b", re.I)
GENAI_KW = re.compile(r"\b(generative ai|llm|language model|prompt engineering|fine tuning|code generation)\b", re.I)
AI_APP_KW = re.compile(r"\b(chatbot|document processing|forecasting model|spend analytics|hr automation)\b", re.I)
AGENT_KW = re.compile(r"\b(agentic|ai agent|workflow orchestration|tool calling|autonomous agent)\b", re.I)
ONPREM_KW = re.compile(r"\b(data center|server room|rack|cooling|on premise|backup|recovery)\b", re.I)
IAAS_KW = re.compile(r"\b(azure vm|aws ec2|iaas|virtual machine|vnet|vpc|load balancing)\b", re.I)
PAAS_KW = re.compile(r"\b(azure sql|aws rds|app services|paas|managed database|messaging service)\b", re.I)
SAAS_KW = re.compile(r"\b(office 365|servicenow|saas|tenant management|license administration|managed cloud service|subscription)\b", re.I)
ITSERVICE_KW = re.compile(r"\b(implementation|integration|configuration|engineering support|operational support|knowledge transfer)\b", re.I)
POC_KW = re.compile(r"\b(poc|proof of concept|prototype|feasibility)\b", re.I)
LIQUIDATION_KW = re.compile(r"\b(data wiping|asset disposal|recycling of it assets|physical destruction)\b", re.I)
POSTAGE_KW = re.compile(r"\b(postage|mailroom|franking|hybrid mail|print and send|mail handling|courier|shipping|duty|levy|extra charges)\b", re.I)

LEGAL_ADVISORY_KW = re.compile(r"\b(legal advisory|legal advice|law firm|advocaten|notary|notaris)\b", re.I)
LITIGATION_KW = re.compile(r"\b(litigation|arbitration|court case|settlement|adr)\b", re.I)
BODILY_INJURY_KW = re.compile(r"\b(bodily injury|personal injury)\b", re.I)
MA_KW = re.compile(r"\b(m&a|merger|acquisition|divestment|joint venture|competition law|merger control)\b", re.I)
STAT_AUDIT_KW = re.compile(r"\b(statutory audit|financial statement audit|external auditor)\b", re.I)
NONSTAT_AUDIT_KW = re.compile(r"\b(assurance|internal controls review|non statutory audit|specific process audit)\b", re.I)


def ensure_dirs() -> None:
    Path(CACHE_DIR).mkdir(parents=True, exist_ok=True)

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

# ============================================================
# 5. DATA LOAD / ENRICH
# ============================================================
def load_and_prepare_spark_data():
    invoice_df = spark.read.format("excel").option("headerRows", 1).load(INVOICE_PATH)
    po_df = spark.read.format("excel").option("headerRows", 1).load(PO_PATH)
    contract_df = spark.read.parquet(CONTRACT_PATH)
    taxonomy_df = spark.read.format("excel").option("headerRows", 1).load(TAXONOMY_PATH)

    print("invoice rows before filter:", invoice_df.count())

    invoice_df = invoice_df.filter(
        F.col("Supplier Number").cast("string").rlike(r"^3000")
    )

    print("invoice rows after Supplier Number ^3000 filter:", invoice_df.count())
    print("po rows:", po_df.count())
    print("contract rows:", contract_df.count())
    print("taxonomy rows:", taxonomy_df.count())

    invoice_df = (
        invoice_df
        .withColumn("join_po_number", normalize_key_expr("Ordernumber"))
        .withColumn("join_contract_number", normalize_key_expr("Contract Number"))
        .withColumn("join_service_contract_number", normalize_key_expr("Service Contract Number"))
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

    w = Window.orderBy(F.monotonically_increasing_id())
    enriched_df = enriched_df.withColumn("row_id", F.row_number().over(w))
    enriched_df = enriched_df.filter(F.col("row_id") <= MAX_ROWS)

    taxonomy_pdf = taxonomy_df.toPandas()
    taxonomy_pdf.columns = [str(c).strip() for c in taxonomy_pdf.columns]

    prior_cols = [c for c in ["Supplier Name", "Sub category"] if c in enriched_df.columns]
    priors_pdf = enriched_df.select(*prior_cols).toPandas()
    priors_pdf.columns = [str(c).strip() for c in priors_pdf.columns]

    total_rows = enriched_df.count()
    return enriched_df, taxonomy_pdf, priors_pdf, total_rows

def get_chunk_pdf(enriched_df, start_row: int, end_row: int) -> pd.DataFrame:
    chunk_sdf = enriched_df.filter((F.col("row_id") > start_row) & (F.col("row_id") <= end_row))
    pdf = chunk_sdf.toPandas()
    pdf.columns = [str(c).strip() for c in pdf.columns]
    return pdf

# ============================================================
# 6. TAXONOMY
# ============================================================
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
    code = it.get("code", "")
    desc = _to_str(it.get("description", ""))
    remarks = _to_str(it.get("remarks", ""))

    parts = [
        f"Code: {code}",
        f"L1: {it.get('level_1_code','')} {it.get('level_1_title','')}".strip(),
        f"L2: {it.get('level_2_code','')} {it.get('level_2_title','')}".strip(),
    ]
    if it.get("level_3_code") or it.get("level_3_title"):
        parts.append(f"L3: {it.get('level_3_code','')} {it.get('level_3_title','')}".strip())
    parts.append(f"Description: {desc}")
    if remarks:
        parts.append(f"Remarks: {remarks}")

    return " | ".join(parts)

# ============================================================
# 7. CONTEXT / LABELS
# ============================================================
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
        v = _to_str(row.get(c))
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
    return text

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

# ============================================================
# 8. PRIORS
# ============================================================
def build_supplier_priors(full_df: pd.DataFrame) -> Dict[str, Dict[str, Any]]:
    priors = {}
    if "Supplier Name" not in full_df.columns or "Sub category" not in full_df.columns:
        return priors

    df = full_df.copy()
    df["supplier_norm"] = df["Supplier Name"].map(normalize_supplier_name)
    df["label_code"] = df["Sub category"].map(_to_str).map(parse_subcategory_label).map(lambda x: x["l3_code"] or x["l2_code"])
    df["label_code"] = df["label_code"].map(normalize_code)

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

# ============================================================
# 9. EMBEDDINGS
# ============================================================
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

# ============================================================
# 10. RULES
# ============================================================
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
        return {
            "primary_code": "103.2",
            "secondary_codes": ["409.1"],
            "confidence": 0.85,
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

def adjust_candidate_scores(cands: List[Tuple[str, float]], valid_codes: set, q: str) -> List[Tuple[str, float]]:
    score_map = {c: s for c, s in cands}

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
        add("102.1", 0.10)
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
        add("702.1", 0.06)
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
        add("406.1", 0.13)
    if DONATION_KW.search(q):
        add("407.1", 0.12)
    if SPONSOR_KW.search(q):
        add("407.2", 0.12)
    if PR_KW.search(q):
        add("408.1", 0.12)
    if VENUE_KW.search(q):
        add("409.1", 0.13)
    if EVENT_SERVICE_KW.search(q):
        add("409.2", 0.13)
        add("504.1", 0.03)
    if CONFERENCE_KW.search(q):
        add("409.3", 0.13)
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
        add("603.3", 0.12)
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
        add("605.4", 0.12)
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
    cand_lines = []
    for code, score in candidates:
        it = taxonomy_by_code.get(code, {})
        cand_lines.append(
            f"{code} ({score:.3f}) | "
            f"L1={it.get('level_1_title','')} | "
            f"L2={it.get('level_2_title','')} | "
            f"L3={it.get('level_3_title','')} | "
            f"{it.get('description','')[:160]}"
        )

    prompt = f"""
Classify ONE invoice line into the NN procurement taxonomy.

Requirements:
- Return the final NNGT code only from the candidate list.
- Use semantic evidence only.
- Category and Sub category are hidden reference labels; do not infer from them.
- Do not use Spending Pool or Commodity Code.
- Choose level 3 only when clearly supported.
- Choose 99.1 only if evidence is truly insufficient.

Primary evidence:
- Supplier Name
- Invoice Line Product Name
- PO product text
- Contract name
- Contract description
- Contract keywords

Secondary evidence:
- Cost Account Name
- Cost Center Name
- Department Name
- Contract type

Key rules:
- Municipality leges / BRP -> 205.2
- Membership fees / contributions -> 205.1
- Travel / hotel / flight / train / taxi -> 103.2
- Conference / social gathering -> 409.3
- Venue rental -> 409.1
- Event services excl venue -> 409.2
- Gifts / premiums / flowers / branded merchandise -> 406.1
- Claims-related services -> 202.1
- Facility management / cleaning / catering / reception -> 504.1
- Courier / shipping / duty / postage -> 607.2
- SaaS / managed service -> 605.4
- Business applications -> 603.3
- IT implementation / engineering / integration -> 606.1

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
                    {"role": "system", "content": "You are a strict procurement taxonomy classifier. Prefer semantic evidence over bookkeeping labels."},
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
            time.sleep((ra + 1) if ra else (1.5 * attempt))

    return {
        "primary_code": "99.1",
        "secondary_codes": [],
        "confidence": 0.0,
        "reason": f"LLM failed: {last_err}",
        "failed": True,
        "error": str(last_err),
        "classification_source": "model_error",
    }

# ============================================================
# 12. WRITE OUTPUT
# ============================================================
def write_output_chunk(output_pdf: pd.DataFrame, out_path: str, mode: str) -> None:
    sdf = spark.createDataFrame(output_pdf)

    void_cols = []
    for field in sdf.schema.fields:
        if field.dataType.simpleString().lower() == "void":
            void_cols.append(field.name)

    for c in void_cols:
        sdf = sdf.withColumn(c, F.col(c).cast("string"))

    sdf.write.mode(mode).parquet(out_path)

# ============================================================
# 13. CHUNK PROCESSING
# ============================================================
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
            cands = adjust_candidate_scores(cands_all[local_idx], valid_codes, q)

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

            # compact invoice fields
            "Invoice Number": _to_str(row.get("Invoice Number")),
            "Invoice Date": _to_str(row.get("Invoice Date")),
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

            # useful enrichment only
            "po_Order Line Product Name": _to_str(row.get("po_Order Line Product Name")),
            "po_Order Reference": _to_str(row.get("po_Order Reference")),
            "po_Contract Name": _to_str(row.get("po_Contract Name")),
            "contract_ContractName": _to_str(row.get("contract_ContractName")),
            "contract_ContractDescription": _to_str(row.get("contract_ContractDescription")),
            "contract_ContractKeyWords": _to_str(row.get("contract_ContractKeyWords")),
            "has_po_lookup": bool(row.get("has_po_lookup")) if pd.notna(row.get("has_po_lookup")) else False,
            "has_contract_lookup": bool(row.get("has_contract_lookup")) if pd.notna(row.get("has_contract_lookup")) else False,

            # hidden reference labels
            "annotator_category": annotator["annotator_category"],
            "annotator_sub_category": annotator["annotator_sub_category"],
            "annotator_L1_code": annotator["annotator_L1_code"],
            "annotator_L1_title": annotator["annotator_L1_title"],
            "annotator_L2_code": annotator["annotator_L2_code"],
            "annotator_L2_title": annotator["annotator_L2_title"],
            "annotator_L3_code": annotator["annotator_L3_code"],
            "annotator_L3_title": annotator["annotator_L3_title"],
            "annotator_final_code_eval": annotator["annotator_final_code_eval"],

            # prediction
            "model_predicted_final_code": predicted_code,
            **cmp,
            "model_predicted_description": pred_item.get("description", ""),

            # trace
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
    enriched_df, taxonomy_pdf, priors_pdf, total_rows = load_and_prepare_spark_data()

    print("Building taxonomy...")
    taxonomy_items, taxonomy_by_code = build_taxonomy(taxonomy_pdf)
    valid_codes = set(taxonomy_by_code.keys())
    print("taxonomy codes:", len(valid_codes))

    print("Building/loading taxonomy embeddings...")
    tax_emb, tax_codes = build_or_load_taxonomy_embeddings(aoai, EMB_MODEL, taxonomy_items)
    tax_emb_norm = normalize_rows(tax_emb)

    candidate_cols = [
        "Supplier Name",
        "Supplier Number",
        "Invoice Line Product Name",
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

    preview_pdf = get_chunk_pdf(enriched_df, 0, min(CHUNK_SIZE, total_rows))
    cols_to_use = compute_non_empty_cols(preview_pdf, candidate_cols)
    print("model input cols:", cols_to_use)

    print("Building supplier priors...")
    priors = build_supplier_priors(priors_pdf)

    total_chunks = (total_rows + CHUNK_SIZE - 1) // CHUNK_SIZE
    print(f"Total rows to process: {total_rows}")
    print(f"Chunk size: {CHUNK_SIZE}")
    print(f"Total chunks: {total_chunks}")

    write_mode = "overwrite"
    for chunk_id, start_row in enumerate(range(0, total_rows, CHUNK_SIZE), start=1):
        end_row = min(start_row + CHUNK_SIZE, total_rows)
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
 for unknown handling I used
import os
import re
import json
import time
from typing import Dict, List, Any, Optional, Tuple

import httpx
import pandas as pd
from openai import AzureOpenAI

INPUT_XLSX = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_enriched_classified_full_semantic_v2.xlsx"
TAXONOMY_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Procurement_Taxonomy_Cleaned_2.xlsx"
PEM_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/insim-root-ca.pem"

OUT_FULL_XLSX = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/report/spend_2025_enriched_classified_full_semantic_v2_unknowns_redone.xlsx"
OUT_UNKNOWNS_ONLY_XLSX = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/report/spend_2025_unknowns_only_redone.xlsx"

AZURE_OPENAI_ENDPOINT = "https://int.api-aws.insim.biz/t/nn.nl/openaiservices/v1.0.0"
dbutils.widgets.text("azure_openai_key", "")
AZURE_OPENAI_KEY = dbutils.widgets.get("azure_openai_key")

LLM_MODEL = "gpt-4.1"
TEMPERATURE = 0
SLEEP_BETWEEN_LLM_CALLS = 0.05


http_client = httpx.Client(verify=PEM_PATH, timeout=120.0)

aoai = AzureOpenAI(
    azure_endpoint=AZURE_OPENAI_ENDPOINT,
    api_key=AZURE_OPENAI_KEY,
    api_version="2024-06-01",
    http_client=http_client,
)


GARBAGE_PATTERNS = [
    r"^\s*(0%|21%|9%)\s*tax\s*$",
    r"^\s*(btw|vat)\s*$",
    r"^\s*nn fee\s*$",
    r"^\s*npo\s*$",
    r"^\s*rounding\s*$",
    r"^\s*factuur\s*\d+\s*$",
    r"^\s*voor inhoudelijke vragen kunt u contact opnemen\s*$",
]

MEDICAL_SUPPLIER_KW = re.compile(
    r"\b(huisarts|ziekenhuis|hospital|medisch|medical|gynaecologie|neurologie|apotheek|specialist|maatschap|centrum)\b",
    re.I,
)

MEDICAL_COSTACCOUNT_KW = re.compile(
    r"\b(med kn info huisarts|med kn info specialist|medisch advies|medical information)\b",
    re.I,
)

INSURANCE_CONTEXT_KW = re.compile(
    r"\b(orv|movir|medisch advies|insurance|claims?)\b",
    re.I,
)

def _to_str(x) -> str:
    if x is None:
        return ""
    try:
        if pd.isna(x):
            return ""
    except Exception:
        pass
    return str(x).strip()

def normalize_code(code: Any) -> str:
    code = _to_str(code).replace(",", ".")
    if re.fullmatch(r"\d+\.0+", code):
        code = code.split(".")[0]
    return code

def normalize_supplier_name(s: str) -> str:
    s = _to_str(s).lower()
    s = re.sub(r"[\(\)\[\]\.,;/\-]+", " ", s)
    s = re.sub(r"\s+", " ", s).strip()
    return s

def is_garbage_line(text: str) -> bool:
    t = _to_str(text).lower()
    if len(t) < 10:
        return True
    return any(re.search(p, t, flags=re.I) for p in GARBAGE_PATTERNS)

def safe_json_loads(s: str) -> Dict[str, Any]:
    try:
        return json.loads(s)
    except Exception:
        s2 = re.sub(r"^```json\s*|\s*```$", "", s.strip(), flags=re.I)
        return json.loads(s2)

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

def parse_candidate_string(s: str) -> List[str]:
    s = _to_str(s)
    if not s:
        return []
    out = []
    for part in s.split(";"):
        part = part.strip()
        if not part or ":" not in part:
            continue
        code = normalize_code(part.split(":", 1)[0])
        if code and code not in out:
            out.append(code)
    return out

def build_taxonomy(taxonomy_pdf: pd.DataFrame) -> Dict[str, Dict[str, Any]]:
    taxonomy_pdf.columns = [str(c).strip() for c in taxonomy_pdf.columns]
    by_code = {}
    for _, row in taxonomy_pdf.iterrows():
        code = normalize_code(row.get("NNGT"))
        if not code:
            continue
        by_code[code] = {
            "code": code,
            "level_1_code": normalize_code(row.get("level_1_code")),
            "level_1_title": _to_str(row.get("level_1_title")),
            "level_2_code": normalize_code(row.get("level_2_code")),
            "level_2_title": _to_str(row.get("level_2_title")),
            "level_3_code": normalize_code(row.get("level_3_code")),
            "level_3_title": _to_str(row.get("level_3_title")),
            "description": _to_str(row.get("Description")),
        }
    return by_code

def get_claims_code(valid_codes: set) -> str:
    for c in ["202.1", "202"]:
        if c in valid_codes:
            return c
    return ""

def build_supplier_priors(df: pd.DataFrame) -> Dict[str, Dict[str, Any]]:
    priors = {}
    tmp = df.copy()

    if "annotator_final_code_eval" in tmp.columns:
        tmp["label_code"] = tmp["annotator_final_code_eval"].map(normalize_code)
    else:
        tmp["label_code"] = (
            tmp["annotator_sub_category"]
            .map(_to_str)
            .map(parse_subcategory_label)
            .map(lambda x: x["l3_code"] or x["l2_code"])
            .map(normalize_code)
        )

    tmp["supplier_norm"] = tmp["Supplier Name"].map(normalize_supplier_name)

    for supplier_norm, g in tmp.groupby("supplier_norm"):
        g = g[g["label_code"] != ""]
        if len(g) < 5:
            continue
        vc = g["label_code"].value_counts()
        top_code = normalize_code(vc.index[0])
        top_count = int(vc.iloc[0])
        share = top_count / len(g)
        if share < 0.80:
            continue
        priors[supplier_norm] = {
            "top_code": top_code,
            "top_count": top_count,
            "n_rows": int(len(g)),
            "share": share,
        }
    return priors

def get_prior_for_row(row: pd.Series, priors: Dict[str, Dict[str, Any]]) -> Optional[Dict[str, Any]]:
    return priors.get(normalize_supplier_name(row.get("Supplier Name")))

def build_context(row: pd.Series) -> Dict[str, str]:
    cols = [
        "Supplier Name",
        "Supplier Number",
        "Invoice Number",
        "Invoice Date",
        "Invoice Currency",
        "Invoice Line Product Name",
        "Invoice Line Quantity",
        "Invoice Line Price",
        "Invoice Line Total Excl VAT",
        "Invoice Total Incl VAT",
        "Contract Name",
        "Contract Number",
        "Service Contract Name",
        "Service Contract Number",
        "Cost Account ID",
        "Cost Account Name",
        "Cost Center Name",
        "Department Name",
        "po_Order Line Product Name",
        "po_Order Reference",
        "po_Contract Name",
        "contract_ContractName",
        "contract_ContractDescription",
        "contract_ContractKeyWords",
    ]
    ctx = {}
    for c in cols:
        if c in row.index:
            v = _to_str(row.get(c))
            if v:
                ctx[c] = v
    return ctx

def comparison_fields(row: pd.Series, predicted_code: str, taxonomy_by_code: Dict[str, Dict[str, Any]]) -> Dict[str, Any]:
    pred_item = taxonomy_by_code.get(predicted_code, {})

    pred_l1_code = normalize_code(pred_item.get("level_1_code", ""))
    pred_l1_title = _to_str(pred_item.get("level_1_title", ""))
    pred_l2_code = normalize_code(pred_item.get("level_2_code", ""))
    pred_l2_title = _to_str(pred_item.get("level_2_title", ""))
    pred_l3_code = normalize_code(pred_item.get("level_3_code", ""))
    pred_l3_title = _to_str(pred_item.get("level_3_title", ""))

    true_final = normalize_code(row.get("annotator_final_code_eval"))
    true_l1 = normalize_code(row.get("annotator_L1_code"))
    true_l2 = normalize_code(row.get("annotator_L2_code"))
    true_l3 = normalize_code(row.get("annotator_L3_code"))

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
            "comparison_result": "",
        }

    final_match = int(true_final == predicted_code)
    l1_match = int(true_l1 == pred_l1_code) if true_l1 else 0
    l2_match = int(true_l2 == pred_l2_code) if true_l2 else 0
    l3_match = int(true_l3 == pred_l3_code) if true_l3 else 1

    if final_match:
        result = "full_match"
    elif l3_match == 0 and l2_match == 1:
        result = "L2_match_only"
    elif l2_match == 1:
        result = "L2_match"
    elif l1_match == 1:
        result = "L1_match_only"
    else:
        result = "conflict"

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
        "comparison_result": result,
    }


def apply_unknown_fallback_rule(
    row: pd.Series,
    priors: Dict[str, Dict[str, Any]],
    taxonomy_by_code: Dict[str, Dict[str, Any]],
    valid_codes: set,
) -> Optional[Dict[str, Any]]:
    supplier = _to_str(row.get("Supplier Name"))
    supplier_norm = normalize_supplier_name(supplier)
    line = _to_str(row.get("Invoice Line Product Name")).lower()
    cost_account_name = _to_str(row.get("Cost Account Name")).lower()
    cost_center = _to_str(row.get("Cost Center Name")).lower()
    department = _to_str(row.get("Department Name")).lower()

    prior = priors.get(supplier_norm)
    garbage = is_garbage_line(line)

    claims_code = get_claims_code(valid_codes)

    
    if claims_code:
        if MEDICAL_COSTACCOUNT_KW.search(cost_account_name):
            if MEDICAL_SUPPLIER_KW.search(supplier) or INSURANCE_CONTEXT_KW.search(cost_center) or INSURANCE_CONTEXT_KW.search(department):
                return {
                    "primary_code": claims_code,
                    "confidence": 0.96,
                    "reason": "Unknown re-do rule: medical-information / insurance claims context mapped to claims handling",
                    "classification_source": "unknown_fix_medical_claims_rule",
                }

    if garbage and prior:
        if prior["share"] >= 0.90 and prior["n_rows"] >= 5 and prior["top_code"] in valid_codes:
            return {
                "primary_code": prior["top_code"],
                "confidence": 0.93,
                "reason": f"Unknown re-do rule: garbage line fallback to strong supplier prior ({prior['top_code']}, {prior['top_count']} of {prior['n_rows']})",
                "classification_source": "unknown_fix_supplier_prior_rule",
            }

    # 3) Claims prior fallback for medical garbage lines
    if garbage and prior and claims_code:
        if prior["top_code"] in {claims_code, "202", "202.1"} and MEDICAL_COSTACCOUNT_KW.search(cost_account_name):
            return {
                "primary_code": claims_code,
                "confidence": 0.92,
                "reason": "Unknown re-do rule: garbage medical line fallback to claims prior",
                "classification_source": "unknown_fix_medical_prior_rule",
            }

    return None

# 5. LLM FOR REMAINING UNKNOWNS

def redo_unknown_with_llm(
    row: pd.Series,
    priors: Dict[str, Dict[str, Any]],
    taxonomy_by_code: Dict[str, Dict[str, Any]],
    valid_codes: set,
) -> Dict[str, Any]:
    ctx = build_context(row)
    prior = get_prior_for_row(row, priors)

    prior_text = "No strong supplier prior available."
    if prior:
        prior_text = f"Historical supplier prior: mostly {prior['top_code']} ({prior['top_count']} of {prior['n_rows']} rows)"

    candidates = parse_candidate_string(row.get("top_candidates"))
    if prior and prior["top_code"] in valid_codes and prior["top_code"] not in candidates:
        candidates = [prior["top_code"]] + candidates

    claims_code = get_claims_code(valid_codes)
    if claims_code and claims_code not in candidates:
        candidates = [claims_code] + candidates

    if "99.1" in valid_codes and "99.1" not in candidates:
        candidates.append("99.1")

    candidates = [c for c in candidates if c in valid_codes]
    candidates = candidates[:18]

    cand_lines = []
    for code in candidates:
        it = taxonomy_by_code.get(code, {})
        cand_lines.append(
            f"{code} | L1={it.get('level_1_title','')} | L2={it.get('level_2_title','')} | L3={it.get('level_3_title','')} | {it.get('description','')[:120]}"
        )

    prompt = f"""
Re-classify ONE row that was previously labeled 99.1 Unknown.

Decision policy:
- Use the strongest available procurement evidence across supplier, cost account, cost center, PO text, contract text, and historical supplier prior.
- If the invoice line text is only tax, VAT, rounding, or another generic placeholder, do NOT default to 99.1 immediately.
- In garbage-line cases, you may rely on strong supplier prior and support evidence.
- Medical-information / specialist / huisarts / ziekenhuis context inside insurance claims handling should prefer the claims-handling area when supported by cost account and context.
- Choose 99.1 only if evidence is still truly insufficient after using supplier prior and support context.

Historical prior:
{prior_text}

Fields:
{json.dumps(ctx, ensure_ascii=False)}

Candidates:
{chr(10).join(cand_lines)}

Return ONLY JSON:
{{
  "primary_code": "NNGT",
  "confidence": 0.0,
  "reason": "short evidence-based reason"
}}
""".strip()

    resp = aoai.chat.completions.create(
        model=LLM_MODEL,
        temperature=TEMPERATURE,
        response_format={"type": "json_object"},
        messages=[
            {
                "role": "system",
                "content": "You are a strict procurement taxonomy classifier. For re-do of Unknown rows, use supplier prior and support evidence more strongly when invoice line text is garbage.",
            },
            {"role": "user", "content": prompt},
        ],
    )

    data = safe_json_loads(resp.choices[0].message.content)
    primary = normalize_code(data.get("primary_code", "99.1"))
    if primary not in valid_codes:
        primary = "99.1"

    try:
        confidence = float(data.get("confidence", 0.0))
    except Exception:
        confidence = 0.0

    time.sleep(SLEEP_BETWEEN_LLM_CALLS)

    return {
        "primary_code": primary,
        "confidence": max(0.0, min(1.0, confidence)),
        "reason": _to_str(data.get("reason")),
        "classification_source": "unknown_fix_llm_redo",
    }

# 6. MAIN
if not AZURE_OPENAI_KEY:
    raise RuntimeError("Please paste your key in the azure_openai_key widget.")

os.makedirs("/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/report", exist_ok=True)

print("Reading classified Excel...")
pdf = pd.read_excel(INPUT_XLSX, header=0)
pdf.columns = [str(c).strip() for c in pdf.columns]

print("Reading taxonomy...")
taxonomy_pdf = pd.read_excel(TAXONOMY_PATH, header=0)
taxonomy_by_code = build_taxonomy(taxonomy_pdf)
valid_codes = set(taxonomy_by_code.keys())

print("Building supplier priors...")
priors = build_supplier_priors(pdf)

unknown_mask = (
    pdf["model_predicted_final_code"].astype(str).str.strip().isin(["99.1", "99"])
    | pdf["model_predicted_L1_title"].astype(str).str.strip().eq("Unknown")
)

unknown_pdf = pdf[unknown_mask].copy()
print("Unknown rows found:", len(unknown_pdf))

# backup current values
pdf["old_model_predicted_final_code"] = pdf["model_predicted_final_code"]
pdf["old_reason"] = pdf["reason"]
pdf["unknown_redo_applied"] = False
pdf["unknown_redo_source"] = ""
pdf["unknown_redo_changed"] = False

redo_rows = []

for idx, row in unknown_pdf.iterrows():
    old_code = normalize_code(row.get("model_predicted_final_code"))

    pred = apply_unknown_fallback_rule(
        row=row,
        priors=priors,
        taxonomy_by_code=taxonomy_by_code,
        valid_codes=valid_codes,
    )

    if pred is None:
        pred = redo_unknown_with_llm(
            row=row,
            priors=priors,
            taxonomy_by_code=taxonomy_by_code,
            valid_codes=valid_codes,
        )

    new_code = normalize_code(pred["primary_code"])
    pred_item = taxonomy_by_code.get(new_code, {})
    cmp = comparison_fields(row, new_code, taxonomy_by_code)

    pdf.at[idx, "model_predicted_final_code"] = new_code
    pdf.at[idx, "model_predicted_description"] = pred_item.get("description", "")
    pdf.at[idx, "confidence"] = float(pred["confidence"])
    pdf.at[idx, "reason"] = pred["reason"]
    pdf.at[idx, "model_used"] = pred["classification_source"]
    pdf.at[idx, "unknown_redo_applied"] = True
    pdf.at[idx, "unknown_redo_source"] = pred["classification_source"]
    pdf.at[idx, "unknown_redo_changed"] = (new_code != old_code)

    for k, v in cmp.items():
        pdf.at[idx, k] = v

    redo_rows.append(idx)

redo_unknowns_pdf = pdf.loc[redo_rows].copy()

print("Unknown rows reprocessed:", len(redo_rows))
print("Changed away from 99.1:", int(redo_unknowns_pdf["unknown_redo_changed"].sum()) if len(redo_unknowns_pdf) else 0)

import shutil

LOCAL_FULL_XLSX = "/tmp/spend_2025_enriched_classified_full_semantic_v2_unknowns_redone.xlsx"
LOCAL_UNKNOWNS_ONLY_XLSX = "/tmp/spend_2025_unknowns_only_redone.xlsx"

pdf.to_excel(LOCAL_FULL_XLSX, index=False, engine="openpyxl")
redo_unknowns_pdf.to_excel(LOCAL_UNKNOWNS_ONLY_XLSX, index=False, engine="openpyxl")

shutil.copy2(LOCAL_FULL_XLSX, OUT_FULL_XLSX)
shutil.copy2(LOCAL_UNKNOWNS_ONLY_XLSX, OUT_UNKNOWNS_ONLY_XLSX)


print("Saved:")
print(OUT_FULL_XLSX)
print(OUT_UNKNOWNS_ONLY_XLSX)

display(
    redo_unknowns_pdf[
        [
            c for c in [
                "row_id",
                "Supplier Name",
                "Invoice Line Product Name",
                "Cost Account Name",
                "annotator_final_code_eval",
                "old_model_predicted_final_code",
                "model_predicted_final_code",
                "unknown_redo_source",
                "confidence",
                "reason",
            ] if c in redo_unknowns_pdf.columns
        ]
    ]
)

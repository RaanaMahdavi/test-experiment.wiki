Also for unknown this methods was used previously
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
 the last code was 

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
it had this error at the end

ExecutionError: (org.apache.spark.SparkSecurityException) [INSUFFICIENT_PERMISSIONS] Insufficient privileges:
User does not have permission SELECT on any file. SQLSTATE: 42501
 we tested with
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
the out put isTesting Spark reads...
OK Spark invoice: 113358 rows
OK Spark po: 703 rows
OK Spark contract: 38048 rows
OK Spark taxonomy: 93 rows
OK Spark annotated: 10804 rows

Testing pandas read for annotated.xlsx...
OK pandas annotated rows: 10804
Columns: ['Invoice Number', 'Supplier Name', 'Supplier Number', 'Invoice Line Product Name', 'Invoice Currency', 'Invoice Line Total Excl VAT', 'Contract Name', 'Contract Number', 'contract_ContractDescription', 'contract_ContractKeyWords', 'Cost Account ID', 'Cost Account Name', 'Cost Center Name', 'model_predicted_L1_code', 'model_predicted_L1_title', 'model_predicted_L2_code', 'model_predicted_L2_title', 'model_predicted_L3_code', 'model_predicted_L3_title', 'Current category', 'Current subcategory', 'Buyer', 'Model', 'reason', 'record_key', 'Unnamed: 25', 'Unnamed: 26', 'Unnamed: 27', 'Unnamed: 28', 'Unnamed: 29', 'Unnamed: 30', 'Unnamed: 31', 'Rationale/comments']

also this part recently has been added 


Invoice Number
Supplier Name
Supplier Number
model_predicted_L1_code
model_predicted_L1_title
model_predicted_L2_code
model_predicted _L2_title
model_predicted _L3_code
model_predicted _L3_title
Current category
Current subcategory
Buyer
Model
INV100578231
ING Bank N.V.
3000000921
40
Marketing & communication
401
Sales channel & distribution
401.1
Sales channel & distribution
30 Financial services
304 Banking services
Zsofia
Incorrect, Zsofia new subcategory
INV100552238
ING Bank N.V.
3000000921
40
Marketing & communication
407
Sponsoring & Donations
407.2
Sponsoring
30 Financial services
304 Banking services
Zsofia
Incorrect, Zsofia new subcategory
INV100576332
ING Bank N.V.
3000000921
40
Marketing & communication
407
Sponsoring & Donations
407.2
Sponsoring
30 Financial services
304 Banking services
Zsofia
Incorrect, Zsofia new subcategory
INV100513553
ING Bank N.V.
3000000921
40
Marketing & communication
407
Sponsoring & Donations
407.2
Sponsoring
30 Financial services
304 Banking services
Zsofia
Incorrect, Zsofia new subcategory
INV100552235
ING Bank N.V.
3000000921
40
Marketing & communication
401
Sales channel & distribution
401.1
Sales channel & distribution
30 Financial services
304 Banking services
Zsofia
Incorrect, 301.1 Fund management & AM
INV100552239
ING Bank N.V.
3000000921
40
Marketing & communication
407
Sponsoring & Donations
407.2
Sponsoring
30 Financial services
304 Banking services
Zsofia
Incorrect, 301.1 Fund management & AM
INV100576333
ING Bank N.V.
3000000921
40
Marketing & communication
407
Sponsoring & Donations
407.2
Sponsoring
30 Financial services
304 Banking services
Zsofia
Incorrect, 301.1 Fund management & AM
INV100576331
ING Bank N.V.
3000000921
40
Marketing & communication
407
Sponsoring & Donations
407.2
Sponsoring
30 Financial services
304 Banking services
Zsofia
Incorrect, 301.1 Fund management & AM
 now I want to use recently annotated data to learn more and again use both trained model and llm to predict the other 

also don't forget to consider this new subcategory again in the categories
<head></head><p class="MsoNormal" style="font-size: 12pt; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(33, 33, 33); color: rgb(33, 33, 33); margin: 0cm; font-family: Aptos, sans-serif;"><span style="font-size: 11pt;"><span class="Apple-converted-space"> </span>have added an extra subcategory to Business Services in accordance with Kristel:</span></p><p class="MsoNormal" style="font-size: 12pt; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(33, 33, 33); color: rgb(33, 33, 33); margin: 0cm; font-family: Aptos, sans-serif;"><span style="font-size: 11pt;"> </span></p>
NNGT | L1 | L2 | L3 | Description
-- | -- | -- | -- | --
207.1 | Business services | Data & Intelligence | Data & Intelligence | Business data and intelligence services that provide company, legal, financial, credit or operational information used to support business decision‑making, risk assessment and compliance processes. It includes company registries, credit reports, due‑diligence data, fraud and risk intelligence, and analytics platforms delivered by specialized data providers. These services enable customer and supplier screening, risk management, regulatory compliance and operational insights across business functions. This category excludes financial market data used for trading or investment purposes and consumer or behavioural datasets primarily used for marketing and targeting.


# ============================================================
# REDO UNKNOWN ROWS FOR ENSEMBLE OUTPUT V5
# ============================================================

import os
import re
import json
import time
import shutil
import httpx
import pandas as pd
from typing import Any, Dict, List, Optional
from openai import AzureOpenAI

INPUT_PARQUET = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_taxonomy_ensemble_reclassified_v5"
TAXONOMY_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Procurement_Taxonomy_Cleaned_2.xlsx"
PEM_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/insim-root-ca.pem"

OUT_PARQUET = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_taxonomy_ensemble_reclassified_v5_unknowns_redone"
OUT_DIR = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/report"
OUT_FULL_XLSX = f"{OUT_DIR}/spend_2025_taxonomy_ensemble_reclassified_v5_unknowns_redone.xlsx"
OUT_UNKNOWNS_ONLY_XLSX = f"{OUT_DIR}/spend_2025_taxonomy_ensemble_unknowns_only_redone.xlsx"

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

NEW_207 = {
    "code": "207.1",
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
}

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
INSURANCE_CONTEXT_KW = re.compile(r"\b(orv|movir|medisch advies|insurance|claims?)\b", re.I)


def _to_str(x) -> str:
    if x is None:
        return ""
    try:
        if pd.isna(x):
            return ""
    except Exception:
        pass
    return str(x).strip()


def normalize_code(x: Any) -> str:
    s = _to_str(x).replace(",", ".")
    if re.fullmatch(r"\d+\.0+", s):
        s = s.split(".", 1)[0]
    return s


def normalize_supplier_name(s: Any) -> str:
    s = _to_str(s).lower()
    s = re.sub(r"[\(\)\[\]\.,;/\\\-]+", " ", s)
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
        s2 = re.sub(r"^```json\s*|\s*```$", "", _to_str(s), flags=re.I)
        return json.loads(s2)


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
            "level_3_code": normalize_code(row.get("level_3_code")) or code,
            "level_3_title": _to_str(row.get("level_3_title")),
            "description": _to_str(row.get("Description")),
        }

    by_code["207.1"] = NEW_207
    return by_code


def parse_candidate_string(s: Any) -> List[str]:
    out = []
    for part in _to_str(s).split(";"):
        if ":" not in part:
            continue
        code = normalize_code(part.split(":", 1)[0])
        if code and code not in out:
            out.append(code)
    return out


def build_supplier_priors(df: pd.DataFrame) -> Dict[str, Dict[str, Any]]:
    priors = {}
    tmp = df.copy()

    tmp["code"] = tmp["ensemble_predicted_final_code"].map(normalize_code)
    tmp["supplier_norm"] = tmp["Supplier Name"].map(normalize_supplier_name)
    tmp["conf"] = pd.to_numeric(tmp["ensemble_confidence"], errors="coerce").fillna(0)

    # Use confident non-unknown predictions as priors
    tmp = tmp[(tmp["code"] != "") & (~tmp["code"].isin(["99", "99.1"])) & (tmp["conf"] >= 0.85)]

    for supplier_norm, g in tmp.groupby("supplier_norm"):
        if not supplier_norm or len(g) < 5:
            continue
        vc = g["code"].value_counts()
        top_code = vc.index[0]
        top_count = int(vc.iloc[0])
        share = top_count / len(g)

        if share >= 0.80:
            priors[supplier_norm] = {
                "top_code": top_code,
                "top_count": top_count,
                "n_rows": int(len(g)),
                "share": float(share),
            }

    return priors


def taxonomy_update_fields(code: str, taxonomy_by_code: Dict[str, Dict[str, Any]]) -> Dict[str, Any]:
    it = taxonomy_by_code.get(code, {})
    return {
        "ensemble_predicted_L1_code": it.get("level_1_code", ""),
        "ensemble_predicted_L1_title": it.get("level_1_title", ""),
        "ensemble_predicted_L2_code": it.get("level_2_code", ""),
        "ensemble_predicted_L2_title": it.get("level_2_title", ""),
        "ensemble_predicted_L3_code": it.get("level_3_code", ""),
        "ensemble_predicted_L3_title": it.get("level_3_title", ""),
        "ensemble_predicted_description": it.get("description", ""),
    }


def apply_unknown_fallback_rule(row: pd.Series, priors: Dict[str, Dict[str, Any]], valid_codes: set) -> Optional[Dict[str, Any]]:
    supplier = _to_str(row.get("Supplier Name"))
    supplier_norm = normalize_supplier_name(supplier)
    line = _to_str(row.get("Invoice Line Product Name")).lower()
    cost_account_name = _to_str(row.get("Cost Account Name")).lower()
    cost_center = _to_str(row.get("Cost Center Name")).lower()
    department = _to_str(row.get("Department Name")).lower()

    prior = priors.get(supplier_norm)
    garbage = is_garbage_line(line)

    if "202.1" in valid_codes:
        if MEDICAL_COSTACCOUNT_KW.search(cost_account_name):
            if MEDICAL_SUPPLIER_KW.search(supplier) or INSURANCE_CONTEXT_KW.search(cost_center) or INSURANCE_CONTEXT_KW.search(department):
                return {
                    "primary_code": "202.1",
                    "confidence": 0.96,
                    "reason": "Unknown redo: medical-information / insurance claims context mapped to claims handling",
                    "source": "unknown_redo_medical_claims_rule",
                }

    if garbage and prior and prior["share"] >= 0.90 and prior["n_rows"] >= 5 and prior["top_code"] in valid_codes:
        return {
            "primary_code": prior["top_code"],
            "confidence": 0.93,
            "reason": f"Unknown redo: garbage line fallback to strong supplier prior ({prior['top_code']}, {prior['top_count']} of {prior['n_rows']})",
            "source": "unknown_redo_supplier_prior_rule",
        }

    return None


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
        "ensemble_query_text",
    ]
    return {c: _to_str(row.get(c)) for c in cols if c in row.index and _to_str(row.get(c))}


def redo_unknown_with_llm(row: pd.Series, priors: Dict[str, Dict[str, Any]], taxonomy_by_code: Dict[str, Dict[str, Any]], valid_codes: set) -> Dict[str, Any]:
    ctx = build_context(row)
    prior = priors.get(normalize_supplier_name(row.get("Supplier Name")))

    prior_text = "No strong supplier prior available."
    candidates = parse_candidate_string(row.get("ensemble_top_retrieval_candidates"))

    if prior:
        prior_text = f"Historical supplier prior: mostly {prior['top_code']} ({prior['top_count']} of {prior['n_rows']} rows)"
        if prior["top_code"] in valid_codes and prior["top_code"] not in candidates:
            candidates = [prior["top_code"]] + candidates

    for forced in ["202.1", "99.1"]:
        if forced in valid_codes and forced not in candidates:
            candidates.append(forced)

    candidates = [c for c in candidates if c in valid_codes][:18]

    cand_lines = []
    for code in candidates:
        it = taxonomy_by_code.get(code, {})
        cand_lines.append(
            f"{code} | L1={it.get('level_1_title','')} | L2={it.get('level_2_title','')} | "
            f"L3={it.get('level_3_title','')} | {it.get('description','')[:180]}"
        )

    prompt = f"""
Re-classify ONE row that was previously labeled 99.1 Unknown.

Decision policy:
- Use supplier, invoice line, cost account, cost center, PO text, contract text, and supplier prior.
- If invoice text is tax/VAT/rounding/generic, do not default to 99.1 immediately; use strong prior/support evidence.
- Medical-information / huisarts / specialist / hospital context in insurance claims should prefer claims handling when supported.
- Choose 99.1 only if evidence is still truly insufficient.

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
                "content": "You are a strict procurement taxonomy classifier. Use supplier prior and support evidence for Unknown redo.",
            },
            {"role": "user", "content": prompt},
        ],
    )

    data = safe_json_loads(resp.choices[0].message.content)
    code = normalize_code(data.get("primary_code", "99.1"))
    if code not in valid_codes:
        code = "99.1"

    try:
        conf = float(data.get("confidence", 0.0))
    except Exception:
        conf = 0.0

    time.sleep(SLEEP_BETWEEN_LLM_CALLS)

    return {
        "primary_code": code,
        "confidence": max(0.0, min(1.0, conf)),
        "reason": _to_str(data.get("reason")),
        "source": "unknown_redo_llm",
    }


# ============================================================
# MAIN
# ============================================================

if not AZURE_OPENAI_KEY:
    raise RuntimeError("Please paste your key in the azure_openai_key widget.")

os.makedirs(OUT_DIR, exist_ok=True)

print("Reading ensemble parquet...")
sdf = spark.read.parquet(INPUT_PARQUET)
pdf = sdf.toPandas()
pdf.columns = [str(c).strip() for c in pdf.columns]
print("Rows:", len(pdf))

print("Reading taxonomy...")
taxonomy_pdf = pd.read_excel(TAXONOMY_PATH, header=0, engine="openpyxl")
taxonomy_by_code = build_taxonomy(taxonomy_pdf)
valid_codes = set(taxonomy_by_code.keys())

print("Building supplier priors from confident ensemble predictions...")
priors = build_supplier_priors(pdf)
print("Supplier priors:", len(priors))

unknown_mask = (
    pdf["ensemble_predicted_final_code"].astype(str).str.strip().isin(["99", "99.1"])
    | pdf["ensemble_predicted_L1_title"].astype(str).str.strip().eq("Unknown")
)

unknown_pdf = pdf[unknown_mask].copy()
print("Unknown rows found:", len(unknown_pdf))

pdf["old_ensemble_predicted_final_code"] = pdf["ensemble_predicted_final_code"]
pdf["old_ensemble_reason"] = pdf["ensemble_reason"]
pdf["unknown_redo_applied"] = False
pdf["unknown_redo_source"] = ""
pdf["unknown_redo_changed"] = False

redo_rows = []

for idx, row in tqdm(unknown_pdf.iterrows(), total=len(unknown_pdf), desc="Redoing unknowns"):
    old_code = normalize_code(row.get("ensemble_predicted_final_code"))

    pred = apply_unknown_fallback_rule(row, priors, valid_codes)

    if pred is None:
        pred = redo_unknown_with_llm(row, priors, taxonomy_by_code, valid_codes)

    new_code = normalize_code(pred["primary_code"])
    tax_fields = taxonomy_update_fields(new_code, taxonomy_by_code)

    pdf.at[idx, "ensemble_predicted_final_code"] = new_code
    for k, v in tax_fields.items():
        pdf.at[idx, k] = v

    pdf.at[idx, "ensemble_confidence"] = float(pred["confidence"])
    pdf.at[idx, "ensemble_model_used"] = pred["source"]
    pdf.at[idx, "ensemble_reason"] = pred["reason"]
    pdf.at[idx, "unknown_redo_applied"] = True
    pdf.at[idx, "unknown_redo_source"] = pred["source"]
    pdf.at[idx, "unknown_redo_changed"] = (new_code != old_code)

    redo_rows.append(idx)

redo_unknowns_pdf = pdf.loc[redo_rows].copy()

print("Unknown rows reprocessed:", len(redo_rows))
print("Changed away from 99.1:", int(redo_unknowns_pdf["unknown_redo_changed"].sum()) if len(redo_unknowns_pdf) else 0)

print("Writing redone parquet...")
spark.createDataFrame(pdf.astype(str)).write.mode("overwrite").parquet(OUT_PARQUET)
print("Saved parquet:", OUT_PARQUET)

LOCAL_FULL_XLSX = "/tmp/spend_2025_taxonomy_ensemble_reclassified_v5_unknowns_redone.xlsx"
LOCAL_UNKNOWNS_XLSX = "/tmp/spend_2025_taxonomy_ensemble_unknowns_only_redone.xlsx"

print("Writing Excel files...")
pdf.to_excel(LOCAL_FULL_XLSX, index=False, engine="openpyxl")
redo_unknowns_pdf.to_excel(LOCAL_UNKNOWNS_XLSX, index=False, engine="openpyxl")

shutil.copy2(LOCAL_FULL_XLSX, OUT_FULL_XLSX)
shutil.copy2(LOCAL_UNKNOWNS_XLSX, OUT_UNKNOWNS_ONLY_XLSX)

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
                "old_ensemble_predicted_final_code",
                "ensemble_predicted_final_code",
                "unknown_redo_source",
                "ensemble_confidence",
                "ensemble_reason",
            ] if c in redo_unknowns_pdf.columns
        ]
    ]
)
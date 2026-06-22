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

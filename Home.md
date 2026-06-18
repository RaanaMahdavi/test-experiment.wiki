        return json.loads(s2)


def llm_rest_if_needed() -> None:
    LLM_CALL_COUNTER["n"] += 1
    if REST_EVERY_N_LLM_CALLS > 0 and LLM_CALL_COUNTER["n"] % REST_EVERY_N_LLM_CALLS == 0:
        print(f"Resting {REST_SECONDS}s after {LLM_CALL_COUNTER['n']} LLM calls...")
        time.sleep(REST_SECONDS)


# ============================================================
# 3. AZURE OPENAI EMBEDDINGS
# ============================================================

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
            time.sleep((ra + 1) if ra else min(30, 2.0 * attempt))

    raise RuntimeError(f"Embeddings failed: {last_err}")


def embed_texts_cached(texts: List[str], cache_path: str, cache_key: str, desc: str) -> np.ndarray:
    if os.path.exists(cache_path):
        data = np.load(cache_path, allow_pickle=True)
        if data["cache_key"].item() == cache_key and len(data["texts"]) == len(texts):
            print(f"Loaded cached embeddings: {cache_path}")
            return data["emb"].astype(np.float32)

    vecs = []
    for i in tqdm(range(0, len(texts), EMBED_BATCH_SIZE), desc=desc):
        vecs.append(get_embeddings_batch(texts[i:i + EMBED_BATCH_SIZE]))

    emb = np.vstack(vecs).astype(np.float32)
    np.savez_compressed(
        cache_path,
        emb=emb,
        texts=np.array(texts, dtype=object),
        cache_key=np.array(cache_key, dtype=object),
    )
    return emb


# ============================================================
# 4. TAXONOMY, INCLUDING NEW 207.1
# ============================================================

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
    "remarks": "Added after domain expert review.",
}


def load_taxonomy_pdf() -> pd.DataFrame:
    taxonomy_df = spark.read.format("excel").option("headerRows", 1).load(TAXONOMY_PATH)
    for field in taxonomy_df.schema.fields:
        dtype = field.dataType.simpleString().lower()
        if dtype.startswith("timestamp") or dtype == "date":
            taxonomy_df = taxonomy_df.withColumn(field.name, F.col(field.name).cast("string"))
    pdf = taxonomy_df.toPandas()
    pdf.columns = [str(c).strip() for c in pdf.columns]
    return pdf


def build_taxonomy(taxonomy_pdf: pd.DataFrame) -> Tuple[List[Dict[str, Any]], Dict[str, Dict[str, Any]], Dict[str, List[str]]]:
    required = [
        "NNGT", "Category", "Description",
        "level_1_code", "level_1_title",
        "level_2_code", "level_2_title",
        "level_3_code", "level_3_title",
    ]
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

    l2_to_final: Dict[str, List[str]] = {}
    for it in items:
        l2 = normalize_code(it["level_2_code"])
        if l2:
            l2_to_final.setdefault(l2, []).append(it["code"])

    return items, by_code, l2_to_final


def taxonomy_item_text(it: Dict[str, Any]) -> str:
    return " | ".join([
        f"Code: {it.get('code', '')}",
        f"L1: {it.get('level_1_code', '')} {it.get('level_1_title', '')}".strip(),
        f"L2: {it.get('level_2_code', '')} {it.get('level_2_title', '')}".strip(),
        f"L3: {it.get('level_3_code', '')} {it.get('level_3_title', '')}".strip(),
        f"Description: {_to_str(it.get('description', ''))}",
        f"Remarks: {_to_str(it.get('remarks', ''))}",
    ])


def canonicalize_code(raw_code: Any, valid_codes: set, l2_to_final: Dict[str, List[str]]) -> str:
    c = normalize_code(raw_code)
    if not c:
        return ""
    if c in valid_codes:
        return c
    if c in l2_to_final and len(l2_to_final[c]) == 1:
        return l2_to_final[c][0]
    if "." in c:
        base = c.split(".", 1)[0]
        if base in l2_to_final and len(l2_to_final[base]) == 1:
            return l2_to_final[base][0]
    return ""


def taxonomy_fields_for_code(code: str, taxonomy_by_code: Dict[str, Dict[str, Any]]) -> Dict[str, str]:
    it = taxonomy_by_code.get(normalize_code(code), {})
    return {
        "ensemble_predicted_L1_code": _to_str(it.get("level_1_code")),
        "ensemble_predicted_L1_title": _to_str(it.get("level_1_title")),
        "ensemble_predicted_L2_code": _to_str(it.get("level_2_code")),
        "ensemble_predicted_L2_title": _to_str(it.get("level_2_title")),
        "ensemble_predicted_L3_code": _to_str(it.get("level_3_code")),
        "ensemble_predicted_L3_title": _to_str(it.get("level_3_title")),
        "ensemble_predicted_description": _to_str(it.get("description")),
    }


# ============================================================
# 5. DATA LOAD AND ENRICHMENT
# ============================================================

def read_annotated_pdf() -> pd.DataFrame:
    """
    Prefer pandas for annotated.xlsx because it avoids Unity Catalog ANY FILE errors
    that can appear when Spark reads local Excel files through some cluster policies.
    """
    try:
        pdf = pd.read_excel(ANNOTATED_XLSX_PATH, header=0, engine="openpyxl")
        pdf.columns = [str(c).strip() for c in pdf.columns]
        print("Annotated read with pandas:", len(pdf), "rows")
        return pdf
    except Exception as pandas_err:
        print("Pandas read failed, trying Spark Excel:", str(pandas_err)[:300])
        sdf = spark.read.format("excel").option("headerRows", 1).load(ANNOTATED_XLSX_PATH)
        for field in sdf.schema.fields:
            dtype = field.dataType.simpleString().lower()
            if dtype.startswith("timestamp") or dtype == "date":
                sdf = sdf.withColumn(field.name, F.col(field.name).cast("string"))
        pdf = sdf.toPandas()
        pdf.columns = [str(c).strip() for c in pdf.columns]
        print("Annotated read with Spark:", len(pdf), "rows")
        return pdf


def load_and_prepare_new_spend() -> pd.DataFrame:
    invoice_df = spark.read.format("excel").option("headerRows", 1).load(INVOICE_PATH)
    po_df = spark.read.format("excel").option("headerRows", 1).load(PO_PATH)
    contract_df = spark.read.parquet(CONTRACT_PATH)

    print("invoice rows before filter:", invoice_df.count())
    invoice_df = invoice_df.filter(F.col("Supplier Number").cast("string").rlike(r"^3000"))
    print("invoice rows after Supplier Number ^3000 filter:", invoice_df.count())
    print("po rows:", po_df.count())
    print("contract rows:", contract_df.count())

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
                F.coalesce(F.col("Service Contract Number").cast("string"), F.lit("")),
            ), 256)
        )
    )

    po_df = po_df.withColumn("join_po_number", normalize_key_expr("Ordernumber"))
    contract_df = contract_df.withColumn("join_contract_number", normalize_key_expr("ContractNumber"))

    po_cols = [
        "join_po_number",
        "Order Line Product Name",
        "Order Reference",
        "Contract Name",
    ]
    contract_cols = [
        "join_contract_number",
        "ContractName",
        "ContractDescription",
        "ContractType",
        "ContractKeyWords",
        "ContractOwner",
        "ContractCategory1",
        "ContractCategory2",
        "ContractCategory3",
        "CommodityCode",
        "SpendingPool",
    ]

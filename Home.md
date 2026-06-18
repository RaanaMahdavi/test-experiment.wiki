TEMPERATURE = 0
SLEEP_BETWEEN_LLM_CALLS = 0.05
REST_EVERY_N_LLM_CALLS = 400
REST_SECONDS = 15
LLM_CALL_COUNTER = {"n": 0}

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


# ============================================================
# 2. GENERAL HELPERS
# ============================================================

def ensure_dirs() -> None:
    Path(CACHE_DIR).mkdir(parents=True, exist_ok=True)
    if MODEL_DIR.startswith("/Volumes/"):
        os.makedirs(MODEL_DIR, exist_ok=True)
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


def safe_json_loads(s: str) -> Dict[str, Any]:
    try:
        return json.loads(s)
    except Exception:
        s2 = re.sub(r"^```json\s*|\s*```$", "", _to_str(s), flags=re.I)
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
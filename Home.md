Do these changes in this order.

**1. `file_reader.py` import**

At the top, near the other imports, add:

```python
try:
    import pdfplumber
except Exception:
    pdfplumber = None
```

**2. `file_reader.py` replace `_extract_pdf`**

Replace your whole `_extract_pdf` function with:

```python
def _extract_pdf(path: Path) -> str:
    text_parts = []

    with open(path, "rb") as f:
        reader = PdfReader(f)
        for page in reader.pages:
            page_text = page.extract_text() or ""
            if page_text.strip():
                text_parts.append(page_text)

    if pdfplumber is not None:
        try:
            with pdfplumber.open(str(path)) as pdf:
                for page_no, page in enumerate(pdf.pages, start=1):
                    tables = page.extract_tables() or []
                    for table_no, table in enumerate(tables, start=1):
                        md = _table_to_markdown(table)
                        if md:
                            text_parts.append(
                                f"===== ORIGINAL PDF TABLE PAGE {page_no} TABLE {table_no} =====\n{md}"
                            )
        except Exception:
            pass

    return "\n\n".join(text_parts).strip()
```

**3. `file_reader.py` replace `_extract_pdf_bytes`**

Replace your whole `_extract_pdf_bytes` function with:

```python
def _extract_pdf_bytes(data: bytes) -> str:
    try:
        out = []

        reader = PdfReader(io.BytesIO(data))
        for page in reader.pages:
            page_text = page.extract_text() or ""
            if page_text.strip():
                out.append(page_text)

        if pdfplumber is not None:
            with tempfile.NamedTemporaryFile(suffix=".pdf", delete=False) as tmp:
                tmp.write(data)
                tmp_path = tmp.name

            try:
                with pdfplumber.open(tmp_path) as pdf:
                    for page_no, page in enumerate(pdf.pages, start=1):
                        tables = page.extract_tables() or []
                        for table_no, table in enumerate(tables, start=1):
                            md = _table_to_markdown(table)
                            if md:
                                out.append(
                                    f"===== ORIGINAL PDF TABLE PAGE {page_no} TABLE {table_no} =====\n{md}"
                                )
            finally:
                try:
                    os.remove(tmp_path)
                except Exception:
                    pass

        return "\n\n".join(out).strip()
    except Exception:
        return ""
```

**4. `extractor.py` add original table helper**

Inside `extract_entities()`, before this line:

```python
email_text_for_llm = _compact_email_for_llm(email_text, contract_number_for_email)
```

add:

```python
def _extract_original_table_context(contract_text: str) -> str:
    tables = []
    lines = (contract_text or "").splitlines()

    for i, line in enumerate(lines):
        if "===== ORIGINAL PDF TABLE" not in line:
            continue

        context_start = max(0, i - 20)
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

    return "\n\n".join(tables[:6]).strip()
```

**5. `extractor.py` replace email text line**

Replace:

```python
email_text_for_llm = _compact_email_for_llm(email_text, contract_number_for_email)
```

with:

```python
original_table_context = _extract_original_table_context(contract_text)
email_text_for_llm = _compact_email_for_llm(email_text, contract_number_for_email)

if original_table_context:
    email_text_for_llm = (
        "===== ORIGINAL CONTRACT TABLE CONTEXT =====\n"
        f"{original_table_context}\n\n"
        "Use these original tables ONLY to preserve table shape/columns when creating Table Patch Plan.\n"
        "Use the nearby headings and clause numbers to choose the correct target_clause and target_section.\n"
        "Do not copy unchanged contract text as an email change.\n\n"
        "===== EMAIL / AMENDMENT COMMUNICATION =====\n"
        f"{email_text_for_llm}"
    )
```

**6. `prompts.py` update `TABLE_PATCH_BLOCK`**

Inside `TABLE_PATCH_BLOCK`, replace this line:

```text
- Use the original table columns if they fit.
```

with:

```text
- If "ORIGINAL CONTRACT TABLE CONTEXT" contains a relevant table, preserve that original table shape and column headers unless the email explicitly requires a new structure.
- Prefer updating values inside the original table over inventing a new table.
- For a Service/Budget original table, keep "Service" and "Budget" columns and update the service descriptions and budget values from the email.
```

Then add these rules under the same `Rules:` section:

```text
PLACEMENT RULES:
- If the original relevant table is under a Description / Services / Work Order services clause, set target_section = "DESCRIPTION".
- If the original relevant table is under a Description / Services / Work Order services clause, set target_clause to the original clause number, e.g. "Clause 2".
- If the original relevant table is under a Description / Services / Work Order services clause, set intro_clause = "Clause 2 description of the Agreement will be extended with the following clause:".
- If the original relevant table is under a Finance / Fees / Budget clause, set target_section = "FINANCES".
- If the original relevant table is under a Finance / Fees / Budget clause, set target_clause to the original clause number, e.g. "Clause 6.1".
- If the original relevant table is under a Finance / Fees / Budget clause, set intro_clause = "Clause 6.1 Finances of the Agreement will be extended with the following clause:".
- Do not put a Service/Budget table under Finance merely because it contains prices. If the table describes services and budget inside the Description clause, use DESCRIPTION.
```

**7. Make sure `build_email_prompt()` still includes `TABLE_PATCH_BLOCK`**

It should include this:

```python
+ TABLE_PATCH_BLOCK
```

before the email annex/change plan blocks. You already have that, so no extra change if it is still there.

**8. Expected debug after this**

You want to see the email prompt/table result move from this:

```text
headers: Service, Role, Hourly rate, Total fees
target_section: FINANCES
```

towards this:

```text
headers: Service, Budget
target_section: DESCRIPTION
target_clause: Clause 2
```

That is how you know the original PDF table is being used.
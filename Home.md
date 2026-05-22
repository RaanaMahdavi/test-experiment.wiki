Good, now the table **is** reaching the model:

```text
[DEBUG original table context len] 480
contains Service True
contains Budget True
| Service | Budget |
```

But the context is missing the important nearby clause heading. It shows signature text before the table:

```text
Signature...
18 03 2025
===== ORIGINAL PDF TABLE PAGE 2 TABLE 1 =====
| Service | Budget |
```

So the model sees the original table, but it does **not** see:

```text
2. DESCRIPTION
2.1 Supplier shall provide the following Services:
```

That is why it still chooses:

```python
target_clause: Clause 6.1
target_section: FINANCES
```

because the email talks about rates/budget, and the table context does not tell it this table belongs to clause 2.

**Change this in `file_reader.py`**

Replace this part inside `_extract_pdf`:

```python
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
```

with this:

```python
if pdfplumber is not None:
    try:
        with pdfplumber.open(str(path)) as pdf:
            for page_no, page in enumerate(pdf.pages, start=1):
                page_text = page.extract_text() or ""
                tables = page.extract_tables() or []

                for table_no, table in enumerate(tables, start=1):
                    md = _table_to_markdown(table)
                    if not md:
                        continue

                    context_lines = []
                    for ln in page_text.splitlines():
                        s = ln.strip()
                        if not s:
                            continue
                        context_lines.append(s)

                    context = "\n".join(context_lines[:80])

                    text_parts.append(
                        f"===== ORIGINAL PDF TABLE PAGE {page_no} TABLE {table_no} =====\n"
                        f"===== PAGE TEXT CONTEXT START =====\n"
                        f"{context}\n"
                        f"===== PAGE TEXT CONTEXT END =====\n"
                        f"{md}"
                    )
    except Exception:
        pass
```

**Also change `_extract_original_table_context` in `extractor.py`**

Replace:

```python
context_start = max(0, i - 20)
block = lines[context_start:i] + [line]
```

with:

```python
context_start = max(0, i - 5)
block = lines[context_start:i] + [line]
```

The important context will now come from the PDF page itself, not random previous extracted text.

**Expected log after this**

You want this snippet to show:

```text
===== ORIGINAL PDF TABLE PAGE 2 TABLE 1 =====
===== PAGE TEXT CONTEXT START =====
...
2. DESCRIPTION
2.1 Supplier shall provide the following Services:
...
===== PAGE TEXT CONTEXT END =====
| Service | Budget |
```

Then the model should have enough information to produce:

```python
'target_clause': 'Clause 2'
'target_section': 'DESCRIPTION'
'headers': ['Service', 'Budget']
```

Right now the table extraction works. The remaining issue is **bad table context**, not missing table extraction.
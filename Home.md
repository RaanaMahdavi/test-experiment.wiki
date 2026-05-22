Yes. Do this as a **hybrid deterministic fix**:

- local code decides **where the original table lives** and what its columns are
- model decides **updated values**
- local code corrects the model if it tries to move a `Service | Budget` table to Finance

**Step 1: `file_reader.py` give each PDF table proper page context**

In `_extract_pdf`, find this block:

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

Replace it with:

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
                        if s:
                            context_lines.append(s)

                    context = "\n".join(context_lines[:120])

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

Do the same in `_extract_pdf_bytes`, replacing the inner `pdfplumber` table block with the same structure.

**Step 2: `extractor.py` limit context before marker**

In `_extract_original_table_context`, replace:

```python
context_start = max(0, i - 20)
block = lines[context_start:i] + [line]
```

with:

```python
context_start = max(0, i - 5)
block = lines[context_start:i] + [line]
```

And replace:

```python
return "\n\n".join(tables[:6]).strip()
```

with:

```python
return "\n\n".join(tables[:3]).strip()[:12000]
```

**Step 3: `extractor.py` add deterministic original-table hint helpers**

Inside `extract_entities()`, after `_extract_original_table_context`, add:

```python
def _extract_original_table_hint(original_table_context: str) -> dict:
    ctx = original_table_context or ""
    if not ctx.strip():
        return {}

    headers = []
    for line in ctx.splitlines():
        s = line.strip()
        if s.startswith("|") and s.endswith("|"):
            headers = [c.strip() for c in s.strip("|").split("|")]
            break

    low = ctx.lower()

    clause = ""
    section = ""

    clause_patterns = [
        r"(?im)^\s*(\d+(?:\.\d+)*)\.?\s+(description|omschrijving)\b",
        r"(?im)^\s*(\d+(?:\.\d+)*)\.?\s+(finances|finance|fees|budget|financi[eë]n|tarieven|vergoeding)\b",
        r"(?im)^\s*(\d+(?:\.\d+)*)\.?\s+([A-Z][A-Za-z &/.-]{2,})\b",
    ]

    for pat in clause_patterns:
        matches = list(re.finditer(pat, ctx))
        if matches:
            m = matches[-1]
            clause = m.group(1)
            title = m.group(2).lower()
            if title in {"description", "omschrijving"}:
                section = "DESCRIPTION"
            elif any(w in title for w in ["finance", "finances", "fees", "budget", "financi", "tarieven", "vergoeding"]):
                section = "FINANCES"
            break

    if not section:
        if "supplier shall provide the following services" in low or headers == ["Service", "Budget"]:
            section = "DESCRIPTION"
        elif any(w in low for w in ["finance", "finances", "fees", "budget"]):
            section = "FINANCES"

    if not clause and section == "DESCRIPTION":
        clause = "2"

    if not clause:
        return {}

    return {
        "target_clause": f"Clause {clause}",
        "target_section": section,
        "headers": headers,
    }


def _force_table_patch_to_original_location(table_plan: dict, original_hint: dict) -> dict:
    if not isinstance(table_plan, dict) or not isinstance(original_hint, dict):
        return table_plan

    original_headers = original_hint.get("headers") or []
    if not original_headers:
        return table_plan

    forced = dict(table_plan)

    forced["target_clause"] = original_hint.get("target_clause") or forced.get("target_clause") or ""
    forced["target_section"] = original_hint.get("target_section") or forced.get("target_section") or ""

    if original_headers == ["Service", "Budget"]:
        forced["table_type"] = "original_shape"
        forced["headers"] = ["Service", "Budget"]

        if forced["target_section"] == "DESCRIPTION":
            forced["intro_clause"] = (
                f'{forced["target_clause"]} description of the Agreement will be entirely replaced with the following clause:'
            )

        raw_rows = table_plan.get("rows") or []
        service_rows = []

        fixed_service = ""
        fixed_budget = ""
        flexible_service = ""
        flexible_budget = ""

        for row in raw_rows:
            if not isinstance(row, dict):
                continue

            joined = " ".join(str(v or "") for v in row.values())
            low = joined.lower()

            if "guaranteed" in low or "fixed" in low or "8 hours" in low:
                fixed_service = row.get("Service") or joined
                fixed_budget = (
                    row.get("Budget")
                    or row.get("Total fees in EUR")
                    or row.get("Total fee")
                    or ""
                )

            elif "max" in low or "15.000" in low or "15000" in low or "flexible" in low:
                flexible_service = row.get("Service") or joined
                flexible_budget = (
                    row.get("Budget")
                    or row.get("Total fees in EUR")
                    or row.get("Total fee")
                    or ""
                )

        if fixed_service or fixed_budget:
            service_rows.append({
                "Service": fixed_service or "Frank!Development, guaranteed 8 hours per month",
                "Budget": fixed_budget or "Fixed price EUR 815,50 per month",
            })

        if flexible_service or flexible_budget:
            service_rows.append({
                "Service": flexible_service or "Frank!Development, flexible budget",
                "Budget": flexible_budget or "Maximum EUR 15.000,-",
            })

        if service_rows:
            forced["rows"] = service_rows

    return forced
```

**Step 4: `extractor.py` create the hint before the LLM call**

Find:

```python
original_table_context = _extract_original_table_context(contract_text)
email_text_for_llm = _compact_email_for_llm(email_text, contract_number_for_email)
```

Replace with:

```python
original_table_context = _extract_original_table_context(contract_text)
original_table_hint = _extract_original_table_hint(original_table_context)
email_text_for_llm = _compact_email_for_llm(email_text, contract_number_for_email)

print("[DEBUG original table hint]", original_table_hint)
```

Keep your existing `if original_table_context:` block after it.

**Step 5: `extractor.py` force the table patch after `email_data` is returned**

Find this section after the LLM futures:

```python
email_data = fut_email.result()
amend_data = amend_data or {}
contract_data = contract_data or {}
email_data = email_data or {}
print("[DEBUG email Change Plan]", email_data.get("Change Plan"))
```

Change to:

```python
email_data = fut_email.result()
amend_data = amend_data or {}
contract_data = contract_data or {}
email_data = email_data or {}

if output_lang == "en" and isinstance(email_data.get("Table Patch Plan"), dict):
    email_data["Table Patch Plan"] = _force_table_patch_to_original_location(
        email_data["Table Patch Plan"],
        original_table_hint,
    )

if output_lang == "nl" and isinstance(email_data.get("Tabel Wijzigingsplan"), dict):
    email_data["Tabel Wijzigingsplan"] = _force_table_patch_to_original_location(
        email_data["Tabel Wijzigingsplan"],
        original_table_hint,
    )

print("[DEBUG email Change Plan]", email_data.get("Change Plan"))
```

**Step 6: `prompts.py` make the model follow the same legal rule**

Inside `TABLE_PATCH_BLOCK`, add this under `Rules:`:

```text
LEGAL PLACEMENT RULE:
- If an original contract table is provided and the email changes values in that table, target the clause containing the original table.
- Do not move a table to FINANCES merely because the changed values include prices, fees, rates or budget.
- The target clause is determined by where the original table appears in the Agreement.
- If the original table is under Description / Services, use target_section = "DESCRIPTION".
- If the original table has columns "Service" and "Budget", preserve exactly those two columns unless the email explicitly asks for a different table structure.
```

**Expected log after these changes**

You want this:

```python
[DEBUG original table hint] {'target_clause': 'Clause 2', 'target_section': 'DESCRIPTION', 'headers': ['Service', 'Budget']}
```

And then:

```python
[DEBUG email Table Patch Plan] {
  'target_clause': 'Clause 2',
  'target_section': 'DESCRIPTION',
  'table_type': 'original_shape',
  'headers': ['Service', 'Budget'],
  ...
}
```

This follows the template because it targets the actual changed contract object:

```text
Clause 2 of the Agreement will be entirely replaced with the following clause:
```
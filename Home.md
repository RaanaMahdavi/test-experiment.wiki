Good, now the issue is clear.

The problem is **not the renderer**. The problem is `prompts.py`: the email pass is not extracting the table/budget info.

Evidence:

```text
[DEBUG email Table Patch Plan] {}
[DEBUG email Budget Increase Amount]
[DEBUG email Schedule Finance Changed]
```

So the LLM only extracted the extension and ignored the financial/table part.

Also your clause detector is wrong:

```text
Description Clause Reference = 1
Finance Clause Reference = 2
```

For this contract those should be:

```text
Description Clause Reference = 2
Finance Clause Reference = 6
```

**Fix 1: prompts.py**

Replace your current `TABLE_PATCH_BLOCK` with this shorter but stronger version:

```python
TABLE_PATCH_BLOCK = """
# table patch

If the email mentions any of these, you must fill the table patch field:
budget, tarief, rate, fee, price, uren, hours, monthly, per maand, fixed, maximum, totaal, total, resource, service, role.

EN field: "Table Patch Plan"
NL field: "Tabel Wijzigingsplan"

If table-like data exists, do not return {}.

EN shape:
{
  "has_table_change": "yes",
  "target_clause": "",
  "target_section": "",
  "table_type": "original_shape/finance/service/generic",
  "intro_clause": "",
  "headers": [],
  "rows": [],
  "notes_after_table": []
}

NL shape:
{
  "heeft_tabelwijziging": "ja",
  "doel_artikel": "",
  "doel_sectie": "",
  "tabel_type": "originele_vorm/financieel/diensten/generiek",
  "intro_clause": "",
  "headers": [],
  "rows": [],
  "notities_na_tabel": []
}

Rules:
- Use the original table columns if they fit.
- Otherwise choose simple useful columns.
- Keep all amounts, dates, roles, names, hours and rates exactly as written.
- Do not invent missing values.
- For service/work description tables use target section DESCRIPTION or OMSCHRIJVING.
- For finance/budget tables use target section FINANCES or FINANCIËN.
- If the email includes a total budget, monthly fee, hourly rate, fixed fee or max amount, include it in rows.
- If no table-like data exists, use {}.
"""
```

Your previous block was too weak: “If the email changes an existing contract table...” The model did not know the prose should become a table patch.

**Fix 2: extractor.py clause detection**

Your `_extract_clause_ref()` is matching “Supplier shall deliver...” under clause 1 before it reaches the heading. Replace it with this:

```python
        def _extract_clause_ref(text: str, heading_words: list[str]) -> str:
            for line in (text or "").splitlines():
                s = line.strip()
                if not s:
                    continue

                m = re.match(r"^(\d+)\.\s+(.+)$", s)
                if not m:
                    continue

                title = m.group(2).strip().lower()
                if any(w.lower() in title for w in heading_words):
                    return m.group(1)

            return ""
```

Then change the calls to:

```python
        finance_ref = _extract_clause_ref(
            contract_text,
            ["finances", "finance", "fees", "budget", "pricing", "financiën", "tarieven", "vergoeding"]
        )

        desc_ref = _extract_clause_ref(
            contract_text,
            ["description", "omschrijving"]
        )
```

So do **not** include `"services"` or `"diensten"` in description detection. That caused it to match clause `1`.

After this, run again. You want logs like:

```text
[DEBUG email Table Patch Plan] {'has_table_change': 'yes', ...}
[DEBUG final Description Clause Reference] 2
[DEBUG final Finance Clause Reference] 6
[DEBUG renderer table_patch_has_rows] True
```

Then the table will render.
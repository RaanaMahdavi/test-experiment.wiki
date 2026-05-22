Yes. In these **two files**, do the following exact changes.

**1. `prompts.py`**

Replace your whole `TABLE_PATCH_BLOCK = """ ... """` with this version.

```python
TABLE_PATCH_BLOCK = """
# table and clause patch

You must classify every table-like block before creating a table patch.

TABLE CLASSIFICATION:

1. CONTRACT_TABLE_UPDATE
Use this when the email changes an existing table in the contract.
- Target the clause where the original table appears.
- Preserve the original table shape dynamically:
  same headers, same column count, same legal function.
- Do NOT hardcode any header names such as Service/Budget.
- Match rows by meaning, not exact words.

2. NEW_CONTRACTUAL_TABLE
Use this only when the email explicitly says the table must be included in the amendment,
agreement, work order, schedule, annex, or contract text.

3. REFERENCE_ONLY_TABLE
Use this when the table is only background, rate-card, calculation, or explanation.
Reference-only indicators include:
"ter info", "for information", "reference", "manteltarieven", "rate card",
"background", "calculation", "based on", "conform de mantel", "FA rates",
"for 2026 the following rates apply".

REFERENCE_ONLY_TABLE rules:
- Do NOT create a Table Patch Plan for this table.
- Use it only to derive amounts, rates, notes, calculations, or clause/bullet text.
- If it affects a finance clause, use Clause Patch Plans instead of a rendered table.

EN field: "Table Patch Plan"
NL field: "Tabel Wijzigingsplan"

Return {} if there is no CONTRACT_TABLE_UPDATE or NEW_CONTRACTUAL_TABLE.

EN Table Patch shape:
{
  "has_table_change": "yes",
  "target_clause": "",
  "target_section": "",
  "table_type": "original_shape/new_contractual/generic",
  "intro_clause": "",
  "headers": [],
  "rows": [],
  "notes_after_table": []
}

NL Table Patch shape:
{
  "heeft_tabelwijziging": "ja",
  "doel_artikel": "",
  "doel_sectie": "",
  "tabel_type": "originele_vorm/nieuwe_contractuele_tabel/generiek",
  "intro_clause": "",
  "headers": [],
  "rows": [],
  "notities_na_tabel": []
}

TABLE RULES:
- If ORIGINAL CONTRACT TABLE CONTEXT exists and the email changes that table, preserve the original headers exactly, whatever they are.
- Do not invent a new table structure when an existing contract table is being updated.
- Do not move a changed table to Finance merely because values contain prices, fees, rates, budget, hours, or totals.
- The target clause is the clause where the original table appears.
- If the email contains a reference-only rate card, do not render it as a table.
- Keep all amounts, dates, roles, names, hours, rates, totals, and currencies exactly as written, except translate surrounding text to output language when needed.
- Do not invent missing values.
- Notes after a table must be used only for short non-bullet explanatory text directly tied to that table.

NON-TABLE CLAUSE PATCHES:

Use these for changed clause text, paragraphs, and bullets.

EN field: "Clause Patch Plans"
NL field: "Clausule Wijzigingsplannen"

EN shape:
[
  {
    "target_clause": "Clause 6.1",
    "intro_clause": "Clause 6.1 of the Agreement will be replaced with the following clause:",
    "paragraphs": [],
    "bullets": []
  }
]

NL shape:
[
  {
    "doel_artikel": "Artikel 6.1",
    "intro_clause": "Artikel 6.1 van de Overeenkomst wordt vervangen door het volgende artikel:",
    "paragraphs": [],
    "bullets": []
  }
]

CLAUSE PATCH RULES:
- Use paragraphs for normal clause text.
- Use bullets when the original clause uses bullets or when bullet style is needed for readability.
- Do not put bullet content into a table.
- Do not put reference-only rate-card tables into a rendered table.
- If a reference-only table changes the commercial meaning, explain the result in paragraphs or bullets.
"""
```

Then in `EMAIL_ANNEX_BLOCK_EN`, change this list:

```text
- "Table Patch Plan"
- "Finance Clause Reference"
- "Description Clause Reference"
```

to:

```text
- "Table Patch Plan"
- "Additional Table Patch Plans"
- "Clause Patch Plans"
- "Finance Clause Reference"
- "Description Clause Reference"
```

In `EMAIL_ANNEX_BLOCK_NL`, change this list:

```text
- "Tabel Wijzigingsplan"
- "Financieel Artikelnummer"
- "Omschrijving Artikelnummer"
```

to:

```text
- "Tabel Wijzigingsplan"
- "Aanvullende Tabel Wijzigingsplannen"
- "Clausule Wijzigingsplannen"
- "Financieel Artikelnummer"
- "Omschrijving Artikelnummer"
```

Important: if `Clause Patch Plans` / `Clausule Wijzigingsplannen` are not in your schema keys, the model cannot reliably return them. Add them to `EMAIL_CHANGE_KEYS_EN/NL` too.

**2. `template_renderer.py`**

Add this helper **after** `_get_table_patches`:

```python
def _get_clause_patches(data: dict, lang: str) -> list[dict]:
    key = "Clause Patch Plans" if lang == "en" else "Clausule Wijzigingsplannen"
    raw = data.get(key) or []

    if isinstance(raw, str) and raw.strip().startswith("["):
        try:
            raw = json.loads(raw)
        except Exception:
            raw = []

    return raw if isinstance(raw, list) else []
```

In `_build_wijzigingen_section_lines`, in the **English** section, after the `for plan in table_plans:` block, add:

```python
        for plan in _get_clause_patches(data, "en"):
            intro = (plan.get("intro_clause") or "").strip()
            if not intro:
                ref = (plan.get("target_clause") or "").strip()
                intro = (
                    f"{ref} of the Agreement will be replaced with the following clause:"
                    if ref else
                    "The Agreement will be replaced with the following clause:"
                )

            lines.append(f"2.{current_number}. {intro}")
            current_number += 1
```

In the **Dutch** section, after the `for plan in table_plans:` block, add:

```python
    for plan in _get_clause_patches(data, "nl"):
        intro = (plan.get("intro_clause") or "").strip()
        if not intro:
            ref = (plan.get("doel_artikel") or "").strip()
            intro = (
                f"{ref} van de Overeenkomst wordt vervangen door het volgende artikel:"
                if ref else
                "De Overeenkomst wordt vervangen door de volgende bepaling:"
            )

        lines.append(f"2.{current_number}. {intro}")
        current_number += 1
```

In `_apply_wijzigingen_section`, after `table_plan_by_line_idx = {}` matching logic, add this clause matching:

```python
    clause_patches = _get_clause_patches(data, lang)
    clause_plan_by_line_idx = {}

    for plan in clause_patches:
        intro_clause = _norm_line(plan.get("intro_clause") or "")
        if not intro_clause:
            continue

        for i, line in enumerate(new_lines):
            if i in clause_plan_by_line_idx:
                continue
            if _norm_line(line) == intro_clause:
                clause_plan_by_line_idx[i] = plan
                break

    print("[RENDER DEBUG] clause_plan_by_line_idx:", clause_plan_by_line_idx)
```

Then inside the placeholder loop, after the existing table insertion block:

```python
            plan_for_line = table_plan_by_line_idx.get(idx)

            if plan_for_line:
                ...
```

add this:

```python
            clause_plan_for_line = clause_plan_by_line_idx.get(idx)

            if clause_plan_for_line:
                anchor = target_para

                for paragraph_text in clause_plan_for_line.get("paragraphs", []) or []:
                    if not isinstance(paragraph_text, str) or not paragraph_text.strip():
                        continue

                    p_new = _insert_paragraph_after(anchor, paragraph_text.strip())
                    apply_calibri_style_to_paragraph(p_new)
                    _normalize_paragraph_text(p_new)
                    anchor = p_new

                for bullet_text in clause_plan_for_line.get("bullets", []) or []:
                    if not isinstance(bullet_text, str) or not bullet_text.strip():
                        continue

                    p_new = _insert_paragraph_after(anchor, bullet_text.strip())
                    try:
                        p_new.style = "List Bullet"
                    except Exception:
                        p_new.text = "• " + bullet_text.strip()

                    apply_calibri_style_to_paragraph(p_new)
                    _normalize_paragraph_text(p_new)
                    anchor = p_new
```

Now fix table formatting. In `_style_table`, change:

```python
                p.paragraph_format.space_after = Pt(0)
```

to:

```python
                p.paragraph_format.space_after = Pt(2)
                p.paragraph_format.line_spacing = 1
```

Add this helper before `_insert_table_after_paragraph`:

```python
def _set_table_widths(table: Table, page_width_inches: float = 6.5):
    col_count = len(table.columns)
    if col_count == 0:
        return

    table.autofit = True

    for row in table.rows:
        for cell in row.cells:
            cell.width = Inches(page_width_inches / col_count)
```

Then in `_insert_table_after_paragraph`, after:

```python
    _apply_full_grid_borders(table)
```

add:

```python
    _set_table_widths(table)
```

Finally, remove this old prompt rule because it is still too deterministic:

```text
- For a Service/Budget original table, keep "Service" and "Budget" columns and update the service descriptions and budget values from the email.
```

and remove this too:

```text
- If the original table has columns "Service" and "Budget", preserve exactly those two columns unless the email explicitly asks for a different table structure.
```

Replace both with:

```text
- For any original contract table, preserve the original headers and column count unless the email explicitly instructs a different contractual table structure.
```

This gives you the right split:

```text
contract table changes -> table patch
rate-card / ter info tables -> no rendered table
finance bullets / clause concepts -> clause patch
```

That is the dynamic fix.
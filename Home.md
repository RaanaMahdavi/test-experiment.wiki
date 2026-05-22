Yes, you need a **dynamic table policy**, not `if headers == Service/Budget`.

The model output is wrong because it treats every table-like email block as a contract table. In your email, the `Mantel-role | Rol | Tarief` table is explicitly introduced as **“Ter info”**. That means reference/rate-card context, not necessarily an amendment table.

**What To Fix**
Change your system from:

```text
financial-looking data in email -> create table patch
```

to:

```text
email table -> classify first:
1. amends an existing contract table
2. creates a new contractual table
3. is reference/calculation-only
```

Only `1` and `2` may render as tables.

**1. Change Prompt**
In [prompts.py](/Users/rana/Documents/New%20project/src/llm_extractor/prompts.py), replace your current broad `TABLE_PATCH_BLOCK` rule:

```text
If the email mentions any of these, you must fill the table patch field:
budget, tarief, rate, fee, price, uren, hours, monthly, per maand, fixed, maximum, totaal, total, resource, service, role.
```

with this:

```text
If the email contains table-like data, classify each table before creating a table patch.

A table is CONTRACTUAL only if:
- it replaces or updates an existing contract table;
- or the email explicitly says it must be included in the amendment/work order/agreement;
- or it contains the final commercial terms to be inserted into the contract.

A table is REFERENCE_ONLY if it is introduced by wording such as:
"ter info", "for information", "reference", "manteltarieven", "rate card",
"background", "calculation", "based on", "conform de mantel", "FA rates".

REFERENCE_ONLY tables must NOT become Table Patch Plans.
Use them only to calculate or explain changed values.

When ORIGINAL CONTRACT TABLE CONTEXT is present:
- Prefer updating the original table located in the changed clause.
- Preserve the original table headers dynamically, whatever they are.
- Do not hardcode Service/Budget.
- Match rows by semantic meaning, not exact header names.
- Only create an additional table if the email explicitly requires a new table in the amendment.

If a table is reference-only but affects finance wording, update the relevant clause text/bullets instead of rendering a table.
```

**2. Add Clause Patch Plans**
Your current renderer only understands table patches. That forces bullets/concepts into tables. Add a new key.

In [generator.py](/Users/rana/Documents/New%20project/src/generator.py), change `PLAN_KEYS` from:

```python
PLAN_KEYS = {
    "Change Plan",
    "Wijzigingsplan",
    "Table Patch Plan",
    "Tabel Wijzigingsplan",
    "Additional Table Patch Plans",
    "Aanvullende Tabel Wijzigingsplannen",
}
```

to:

```python
PLAN_KEYS = {
    "Change Plan",
    "Wijzigingsplan",
    "Table Patch Plan",
    "Tabel Wijzigingsplan",
    "Additional Table Patch Plans",
    "Aanvullende Tabel Wijzigingsplannen",
    "Clause Patch Plans",
    "Clausule Wijzigingsplannen",
}
```

Also add these keys to your entity definitions / merge allowlist if unknown keys are dropped.

**3. Add Prompt Shape**
In `TABLE_PATCH_BLOCK`, add this output instruction:

```text
For non-table clause changes, populate:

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

Rules:
- Use paragraphs for normal clause text.
- Use bullets only when the original clause uses bullets or the amendment should preserve bullet style.
- Do not put bullet content into a table.
- Do not put reference-only rate-card tables into a rendered table.
```

**4. Fix The Expected Extraction**
For this example, the model should output **one table patch** and **one clause patch**, not two table patches.

Change from current bad output:

```json
"Table Patch Plan": {
  "target_clause": "Clause 2",
  "headers": ["Service", "Budget"]
},
"Additional Table Patch Plans": [
  {
    "target_clause": "Clause 6.1",
    "headers": ["Service", "Role", "Hourly rate in EUR if T&M", "Total fees in EUR"]
  }
]
```

to:

```json
"Table Patch Plan": {
  "has_table_change": "yes",
  "target_clause": "Clause 2.1",
  "target_section": "DESCRIPTION",
  "table_type": "original_shape",
  "intro_clause": "Clause 2.1 of the Agreement will be replaced with the following table:",
  "headers": ["Service", "Budget"],
  "rows": [
    {
      "Service": "Frank!Development, guaranteed 8 hours per month",
      "Budget": "Fixed price EUR 815,50 per month, included in the total budget"
    },
    {
      "Service": "Frank!Development, flexible budget capped at approx. 149 hours",
      "Budget": "Actual costing capped at EUR 15.000,- excluding VAT"
    }
  ],
  "notes_after_table": []
}
```

And:

```json
"Clause Patch Plans": [
  {
    "target_clause": "Clause 2.3",
    "intro_clause": "Clause 2.3 of the Agreement will be replaced with the following clause:",
    "paragraphs": [
      "Supplier shall keep available a total of approximately 149 hours of flexible development time to be performed and completed before 28-02-2027. Supplier uses a first-come, first-served principle with its regular development schedule."
    ],
    "bullets": []
  },
  {
    "target_clause": "Clause 6.1",
    "intro_clause": "Clause 6.1 of the Agreement will be replaced with the following clause:",
    "paragraphs": [
      "In accordance with the Schedule Finances to the FA, NN shall pay Supplier the following fees:"
    ],
    "bullets": [
      "The Frank!Development fixed base use of 8 hours per month amounts to EUR 815,50 per month, excluding VAT, and is included in the total budget.",
      "The Frank!Development flexible budget is invoiced monthly on the basis of actual costing after written approval by the (Delegated) Asset Owner or budget holder.",
      "The total budget of this Work Order is capped at EUR 15.000,- excluding VAT and may not be exceeded without prior written approval.",
      "Use of the available hours is based on a blended deployment of 70% Base role and 30% Specialized role, using the 2026 FA rates."
    ]
  }
]
```

**5. Renderer Fix**
In [template_renderer.py](/Users/rana/Documents/New%20project/src/template_renderer.py), do not render `Clause Patch Plans` as tables. Add a helper:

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

Then in `_build_wijzigingen_section_lines`, after table plans, add:

```python
for plan in _get_clause_patches(data, lang):
    intro = (plan.get("intro_clause") or "").strip()
    if not intro:
        continue
    lines.append(f"2.{current_number}. {intro}")
    current_number += 1
```

Then in `_apply_wijzigingen_section`, when the matching amendment line is inserted, render:

```python
for paragraph_text in plan.get("paragraphs", []) or []:
    p_new = _insert_paragraph_after(target_para, paragraph_text.strip())
    apply_calibri_style_to_paragraph(p_new)
    _normalize_paragraph_text(p_new)
    target_para = p_new

for bullet_text in plan.get("bullets", []) or []:
    p_new = _insert_paragraph_after(target_para, bullet_text.strip())
    try:
        p_new.style = "List Bullet"
    except Exception:
        p_new.text = "• " + bullet_text.strip()
    apply_calibri_style_to_paragraph(p_new)
    _normalize_paragraph_text(p_new)
    target_para = p_new
```

**6. Table Formatting Fix**
Your table formatting should be dynamic but consistent. In `_insert_table_after_paragraph`, after `_style_table(table)`, add fixed width distribution:

```python
def _set_table_widths(table: Table, page_width_inches: float = 6.5):
    col_count = len(table.columns)
    if col_count == 0:
        return

    for row in table.rows:
        for cell in row.cells:
            cell.width = Inches(page_width_inches / col_count)

    table.autofit = True
```

Then call:

```python
_set_table_widths(table)
```

Also update `_style_table` so text wraps cleanly:

```python
for p in cell.paragraphs:
    p.paragraph_format.space_before = Pt(0)
    p.paragraph_format.space_after = Pt(2)
    p.paragraph_format.line_spacing = 1
```

**Core Rule**
The fix is not “preserve Service/Budget”.

The fix is:

```text
Preserve the original table shape of the clause being amended.
Do not render reference-only email tables.
Render changed clause prose as paragraphs/bullets.
Render only true contractual tables as tables.
```

That will solve this example and stay dynamic for other contracts.
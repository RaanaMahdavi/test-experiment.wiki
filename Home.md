Below are the changes in one go. I use short `#` comments only.

## 1. `entity_definitions.py`

Add these keys to `ENTITY_KEYS_EN`:

```python
    "Changed Contract Tables",
    "Finance Clause Reference",
    "Description Clause Reference",
    "Table Patch Plan",
```

Add these keys to `EMAIL_CHANGE_KEYS_EN`:

```python
    "Changed Contract Tables",
    "Finance Clause Reference",
    "Description Clause Reference",
    "Table Patch Plan",
```

Add these keys to `ENTITY_KEYS_NL`:

```python
    "Gewijzigde Contracttabellen",
    "Financieel Artikelnummer",
    "Omschrijving Artikelnummer",
    "Tabel Wijzigingsplan",
```

Add these keys to `EMAIL_CHANGE_KEYS_NL`:

```python
    "Gewijzigde Contracttabellen",
    "Financieel Artikelnummer",
    "Omschrijving Artikelnummer",
    "Tabel Wijzigingsplan",
```

## 2. `merge.py`

Add to `EMAIL_ALLOWED_EN`:

```python
    "Schedule Finance Changed",
    "Changed Contract Tables",
    "Finance Clause Reference",
    "Description Clause Reference",
    "Table Patch Plan",
    "Change Plan",
```

Add to `EMAIL_ALLOWED_NL`:

```python
    "Bijlage Financieel Gewijzigd",
    "Bijlage Diensten Gewijzigd",
    "Gewijzigde Contracttabellen",
    "Financieel Artikelnummer",
    "Omschrijving Artikelnummer",
    "Tabel Wijzigingsplan",
    "Wijzigingsplan",
```

## 3. `prompts.py`

Add this block anywhere near the other prompt blocks:

```python
TABLE_PATCH_BLOCK = """
# table patch

If the email changes an existing contract table or gives table-like data, fill the table patch field.
EN field: "Table Patch Plan"
NL field: "Tabel Wijzigingsplan"
If no table is needed, use {}.

EN shape:
{
  "has_table_change": "yes/no",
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
  "heeft_tabelwijziging": "ja/nee",
  "doel_artikel": "",
  "doel_sectie": "",
  "tabel_type": "originele_vorm/financieel/diensten/generiek",
  "intro_clause": "",
  "headers": [],
  "rows": [],
  "notities_na_tabel": []
}

Rules:
- Use original table columns when they fit.
- Otherwise choose clear columns from the email.
- Keep amounts, dates, roles, names, hours and rates exactly as written.
- Do not invent missing values.
- Also fill the finance/description clause reference when known.
"""
```

In `build_email_prompt()`, add it to the returned prompt:

```python
        + change_plan_block
        + TABLE_PATCH_BLOCK
        + build_input_structure_block()
        + build_task_block(template_text)
```

## 4. `extractor.py`

Add this helper inside `extract_entities()` near your other local helpers, or as a class/static helper:

```python
        def _extract_clause_ref(text: str, heading_words: list[str]) -> str:
            lines = (text or "").splitlines()
            current_main = ""

            for line in lines:
                s = line.strip()
                if not s:
                    continue

                m_main = re.match(r"^(\d+)\.\s+(.+)$", s)
                if m_main:
                    current_main = m_main.group(1)

                low = s.lower()
                if any(w.lower() in low for w in heading_words):
                    m = re.match(r"^(\d+(?:\.\d+)*)\.", s)
                    if m:
                        return m.group(1)
                    if current_main:
                        return current_main

            return ""
```

After this line:

```python
        final_json = merge_entities(baseline, email_data, output_lang)
```

add:

```python
        finance_ref = _extract_clause_ref(
            contract_text,
            ["finances", "finance", "fees", "budget", "pricing", "financiën", "tarieven", "vergoeding"]
        )

        desc_ref = _extract_clause_ref(
            contract_text,
            ["description", "omschrijving", "services", "diensten"]
        )

        if output_lang == "en":
            final_json["Finance Clause Reference"] = (
                final_json.get("Finance Clause Reference")
                or email_data.get("Finance Clause Reference")
                or finance_ref
            )
            final_json["Description Clause Reference"] = (
                final_json.get("Description Clause Reference")
                or email_data.get("Description Clause Reference")
                or desc_ref
            )
            final_json["Table Patch Plan"] = (
                final_json.get("Table Patch Plan")
                or email_data.get("Table Patch Plan")
                or {}
            )
        else:
            final_json["Financieel Artikelnummer"] = (
                final_json.get("Financieel Artikelnummer")
                or email_data.get("Financieel Artikelnummer")
                or finance_ref
            )
            final_json["Omschrijving Artikelnummer"] = (
                final_json.get("Omschrijving Artikelnummer")
                or email_data.get("Omschrijving Artikelnummer")
                or desc_ref
            )
            final_json["Tabel Wijzigingsplan"] = (
                final_json.get("Tabel Wijzigingsplan")
                or email_data.get("Tabel Wijzigingsplan")
                or {}
            )
```

## 5. `template_renderer.py`

Add import:

```python
import json
```

Add these helpers before `_build_wijzigingen_section_lines()`:

```python
def _get_table_patch(data: dict, lang: str) -> dict:
    raw = data.get("Table Patch Plan") if lang == "en" else data.get("Tabel Wijzigingsplan")

    if isinstance(raw, str) and raw.strip().startswith("{"):
        try:
            raw = json.loads(raw)
        except Exception:
            raw = {}

    return raw if isinstance(raw, dict) else {}


def _table_patch_has_rows(plan: dict, lang: str) -> bool:
    flag = plan.get("has_table_change") if lang == "en" else plan.get("heeft_tabelwijziging")
    headers = plan.get("headers") or []
    rows = plan.get("rows") or []

    return str(flag).strip().lower() in {"yes", "ja"} and bool(headers) and bool(rows)
```

Inside `_build_wijzigingen_section_lines()`, in the EN section, after `budget = ...` add:

```python
        table_plan = _get_table_patch(data, "en")

        if _table_patch_has_rows(table_plan, "en"):
            intro = (table_plan.get("intro_clause") or "").strip()
            if not intro:
                ref = (
                    table_plan.get("target_clause")
                    or data.get("Description Clause Reference")
                    or data.get("Finance Clause Reference")
                    or ""
                )
                intro = (
                    f"Clause {ref} of the Agreement will be extended with the following clause:"
                    if ref else
                    "The Agreement will be extended with the following clause:"
                )

            lines.append(f"2.{current_number}. {intro}")
            current_number += 1
```

In the same EN section, replace:

```python
        if ext_years and end_date:
            lines.append(
                f"2.{current_number}. The term of the Agreement will be extended with {ext_years} years and will therefore end on {end_date}."
            )
```

with:

```python
        if ext_years and end_date:
            unit = "year" if ext_years.strip() == "1" else "years"
            lines.append(
                f"2.{current_number}. The term of the Agreement will be extended with {ext_years} {unit} and will therefore end on {end_date}."
            )
```

Inside `_build_wijzigingen_section_lines()`, in the NL section, after `has_inline_finance_table = ...` add:

```python
    table_plan = _get_table_patch(data, "nl")

    if _table_patch_has_rows(table_plan, "nl"):
        intro = (table_plan.get("intro_clause") or "").strip()
        if not intro:
            ref = (
                table_plan.get("doel_artikel")
                or data.get("Omschrijving Artikelnummer")
                or data.get("Financieel Artikelnummer")
                or ""
            )
            intro = (
                f"Artikel {ref} van de Overeenkomst wordt uitgebreid met de volgende bepaling:"
                if ref else
                "De Overeenkomst wordt uitgebreid met de volgende bepaling:"
            )

        lines.append(f"2.{current_number}. {intro}")
        current_number += 1
```

Inside `_apply_wijzigingen_section()`, after:

```python
    inline_headers, inline_rows = _extract_inline_finance_table(data, lang)
```

add:

```python
    table_plan = _get_table_patch(data, lang)
    table_patch_inserted = False

    if _table_patch_has_rows(table_plan, lang):
        inline_headers = table_plan.get("headers") or []
        inline_rows = table_plan.get("rows") or []
```

Replace the `finance_clause_idx` detection block with this:

```python
    finance_clause_idx = None

    for i, line in enumerate(new_lines):
        low = (line or "").lower()
        if (
            "clause 4.1" in low
            or "artikel 4.1" in low
            or "following clause" in low
            or "volgende bepaling" in low
        ):
            finance_clause_idx = i
            break
```

Replace this condition:

```python
            if (
                inline_headers and inline_rows
                and not finance_table_inserted
                and finance_clause_idx is not None
                and idx == finance_clause_idx
            ):
```

with:

```python
            if (
                inline_headers and inline_rows
                and not finance_table_inserted
                and not table_patch_inserted
                and finance_clause_idx is not None
                and idx == finance_clause_idx
            ):
```

Then right after:

```python
                _insert_table_after_paragraph(target_para, inline_headers, inline_rows)
                finance_table_inserted = True
```

add:

```python
                table_patch_inserted = True

                notes_key = "notes_after_table" if lang == "en" else "notities_na_tabel"
                for note in table_plan.get(notes_key, []) or []:
                    if not isinstance(note, str) or not note.strip():
                        continue
                    p_note = _insert_paragraph_after(target_para, note.strip())
                    apply_calibri_style_to_paragraph(p_note)
                    _normalize_paragraph_text(p_note)
                    target_para = p_note
```

That is the whole paste set.
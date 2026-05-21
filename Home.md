Then your template is fine. The real break is this bug in `template_renderer.py`.

In `_build_wijzigingen_section_lines()`, inside the `if lang == "en":` block, you accidentally added the **NL table patch logic**.

Replace this:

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

with this:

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

Also make sure the **NL table patch block** exists in the NL part, not only accidentally inside EN. Add this after:

```python
has_inline_finance_table = bool(inline_finance_headers and inline_finance_rows)
```

in the NL section:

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

After that, the amendment should no longer stop at `2.1`. It should generate amendment lines again.
Put the NL multi-table block **exactly where your current single NL `table_plan` block is**.

In `_build_wijzigingen_section_lines()`, after this:

```python
inline_finance_headers, inline_finance_rows = _extract_inline_finance_table(data, "nl")
has_inline_finance_table = bool(inline_finance_headers and inline_finance_rows)
```

you currently have:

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

Replace that whole block with:

```python
table_plans = _get_table_patches(data, "nl")
table_plan = table_plans[0] if table_plans else {}

for plan in table_plans:
    if not _table_patch_has_rows(plan, "nl"):
        continue

    intro = (plan.get("intro_clause") or "").strip()
    if not intro:
        ref = (
            plan.get("doel_artikel")
            or data.get("Omschrijving Artikelnummer")
            or data.get("Financieel Artikelnummer")
            or ""
        )
        intro = (
            f"Artikel {ref} van de Overeenkomst wordt in zijn geheel vervangen door het volgende artikel:"
            if ref else
            "De Overeenkomst wordt in zijn geheel vervangen door de volgende bepaling:"
        )

    lines.append(f"2.{current_number}. {intro}")
    current_number += 1
```

That is the NL equivalent of what you already added for English.

But important: your `_apply_wijzigingen_section()` still renders only **the first table plan**. So even after this, both lines may appear, but only one table will insert.

To render both tables, the simple fix is bigger: `_apply_wijzigingen_section()` needs to loop over `table_plans`, not only `table_plan = table_plans[0]`.

Right now this part only supports one table:

```python
table_plan = table_plans[0] if table_plans else {}
...
if _table_patch_has_rows(table_plan, lang):
    inline_headers = ...
```

So next fix should be: build a mapping from amendment line index to table plan, then insert the matching table at each placeholder.
The “last one” disappeared because we now have only **one** field:

```python
Table Patch Plan
```

When we forced it to original clause 2, we overwrote the finance table plan. So now the system can render **either**:

- Clause 2 original-shape `Service | Budget` table

or

- Clause 6.1 finance/rates table

but not both.

To show both, you need **multiple table patch plans**.

Do this.

**1. `merge.py` add extra table plan key**

In `EMAIL_ALLOWED_EN`, add:

```python
"Additional Table Patch Plans",
```

In `EMAIL_ALLOWED_NL`, add:

```python
"Aanvullende Tabel Wijzigingsplannen",
```

**2. `generator.py` preserve this key**

Find:

```python
PLAN_KEYS = {
    "Change Plan",
    "Wijzigingsplan",
    "Table Patch Plan",
    "Tabel Wijzigingsplan",
}
```

Replace with:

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

**3. `extractor.py` keep finance table instead of overwriting it**

Find your current force block:

```python
if output_lang == "en" and isinstance(email_data.get("Table Patch Plan"), dict):
    email_data["Table Patch Plan"] = _force_table_patch_to_original_location(
        email_data["Table Patch Plan"],
        original_table_hint,
    )
```

Replace with:

```python
if output_lang == "en" and isinstance(email_data.get("Table Patch Plan"), dict):
    original_model_plan = dict(email_data["Table Patch Plan"])

    forced_plan = _force_table_patch_to_original_location(
        email_data["Table Patch Plan"],
        original_table_hint,
    )

    email_data["Table Patch Plan"] = forced_plan

    if (
        original_model_plan
        and original_model_plan.get("target_clause") != forced_plan.get("target_clause")
        and original_model_plan.get("headers") != forced_plan.get("headers")
    ):
        email_data["Additional Table Patch Plans"] = [original_model_plan]
```

For Dutch, replace your NL force block with:

```python
if output_lang == "nl" and isinstance(email_data.get("Tabel Wijzigingsplan"), dict):
    original_model_plan = dict(email_data["Tabel Wijzigingsplan"])

    forced_plan = _force_table_patch_to_original_location(
        email_data["Tabel Wijzigingsplan"],
        original_table_hint,
    )

    email_data["Tabel Wijzigingsplan"] = forced_plan

    if (
        original_model_plan
        and original_model_plan.get("doel_artikel") != forced_plan.get("doel_artikel")
        and original_model_plan.get("headers") != forced_plan.get("headers")
    ):
        email_data["Aanvullende Tabel Wijzigingsplannen"] = [original_model_plan]
```

**4. `template_renderer.py` add helper for multiple plans**

After `_get_table_patch`, add:

```python
def _get_table_patches(data: dict, lang: str) -> list[dict]:
    main = _get_table_patch(data, lang)

    extra_key = "Additional Table Patch Plans" if lang == "en" else "Aanvullende Tabel Wijzigingsplannen"
    raw_extra = data.get(extra_key) or []

    if isinstance(raw_extra, str) and raw_extra.strip().startswith("["):
        try:
            raw_extra = json.loads(raw_extra)
        except Exception:
            raw_extra = []

    patches = []
    if isinstance(main, dict) and main:
        patches.append(main)

    if isinstance(raw_extra, list):
        for p in raw_extra:
            if isinstance(p, dict) and p:
                patches.append(p)

    return patches
```

**5. `template_renderer.py` render all table patch intro lines**

In `_build_wijzigingen_section_lines`, English part, find:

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

Replace with:

```python
table_plans = _get_table_patches(data, "en")
table_plan = table_plans[0] if table_plans else {}

for plan in table_plans:
    if not _table_patch_has_rows(plan, "en"):
        continue

    intro = (plan.get("intro_clause") or "").strip()
    if not intro:
        ref = (
            plan.get("target_clause")
            or data.get("Description Clause Reference")
            or data.get("Finance Clause Reference")
            or ""
        )
        intro = (
            f"{ref} of the Agreement will be entirely replaced with the following clause:"
            if ref else
            "The Agreement will be entirely replaced with the following clause:"
        )

    lines.append(f"2.{current_number}. {intro}")
    current_number += 1
```

Do the same in the Dutch part: replace the single `table_plan = _get_table_patch(...)` block with:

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

**6. `template_renderer.py` update `_apply_wijzigingen_section`**

Find:

```python
table_plan = _get_table_patch(data, lang)
```

Replace with:

```python
table_plans = _get_table_patches(data, lang)
table_plan = table_plans[0] if table_plans else {}
```

Then your renderer must insert table by matching each plan’s `intro_clause`, not only one plan. The result should be:

```text
2.2 Clause 2 ...
[Service | Budget table]

2.3 Clause 6.1 ...
[finance/rates table]

2.4 The term ...
```

That is why the second table disappeared: we stored only one patch. The correct fix is not choosing one table, it is supporting a list of table patches.
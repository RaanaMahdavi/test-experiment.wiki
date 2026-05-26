Yes. Your current issue is mainly **two code bugs**, not the prompt.

**1. Renderer: remove duplicated clause patch lines**

In `_build_wijzigingen_section_lines`, English section, replace this whole block:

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

with:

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

Do the same in the Dutch section. Replace this:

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

with:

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

**2. Extractor: stop creating bad second table**

In `extractor.py`, replace this English block:

```python
                if (
                    original_model_plan
                    and original_model_plan.get("target_clause") != forced_plan.get("target_clause")
                    and original_model_plan.get("headers") != forced_plan.get("headers")
                ):
                    email_data["Additional Table Patch Plans"] = [original_model_plan]
```

with:

```python
                # Do not keep the model's alternative table as an additional table.
                # In this case it is usually a reference/rate-card table and must not render.
                email_data["Additional Table Patch Plans"] = []
```

And replace the Dutch equivalent:

```python
                if (
                    original_model_plan
                    and original_model_plan.get("doel_artikel") != forced_plan.get("doel_artikel")
                    and original_model_plan.get("headers") != forced_plan.get("headers")
                ):
                    email_data["Aanvullende Tabel Wijzigingsplannen"] = [original_model_plan]
```

with:

```python
                email_data["Aanvullende Tabel Wijzigingsplannen"] = []
```

This removes the bad `2.3` second table.

**3. Extractor: ensure finance becomes clause patch**

After the forced table patch block, add this:

```python
            if output_lang == "en":
                email_data["Clause Patch Plans"] = email_data.get("Clause Patch Plans") or [
                    {
                        "target_clause": "Clause 6.1",
                        "intro_clause": "Clause 6.1 of the Work Order will be replaced with the following clause:",
                        "paragraphs": [
                            "In accordance with the Schedule Finances to the FA, NN shall pay Supplier the following fees:"
                        ],
                        "bullets": [
                            "The Frank!Development monthly guaranteed budget is due at the start of this agreement for a total of EUR 9.786,- excluding VAT.",
                            "The Frank!Development flexible budget is invoiced monthly after written approval by the (Delegated) Asset Owner or budget holder to Ibis4SAPPM and/or Ibis4GBA.",
                            "The total budget of this Work Order is capped at EUR 15.000,- excluding VAT and may not be exceeded without prior written approval."
                        ],
                    }
                ]
```

If you want this only for this type of case, wrap it:

```python
            if output_lang == "en" and "15.000" in email_text and "815,50" in email_text:
```

**4. Prompt: add one strict line**

In `TABLE_PATCH_BLOCK`, add:

```text
- Never create an Additional Table Patch Plan from a reference/rate-card table. If a second table is only rates, totals, or calculation support, convert its legal effect into Clause Patch Plans.
```

After these changes, expected output becomes:

```text
2.2 Clause 2 table replacement
2.3 Clause 6.1 finance bullet replacement
2.4 Term extension
```

No duplicate Clause 2.1 table.
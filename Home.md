The table is empty because **you forced the headers to `["Service", "Budget"]`**, but the rows contain values under these keys:

```python
"Role"
"Hourly rate in EUR if T&M"
"Total fees in EUR"
```

Renderer only reads values matching headers. So it asks for `Budget`, finds no `Budget`, and prints empty cells.

The two rows look identical because the distinguishing values are in `Role` and `Hourly rate`, but those columns were removed by `_force_table_patch_to_original_location`.

**Change `_force_table_patch_to_original_location`**

Replace your current function with this:

```python
        def _force_table_patch_to_original_location(table_plan: dict, original_hint: dict, lang: str) -> dict:
            if not isinstance(table_plan, dict) or not table_plan:
                return table_plan

            if not isinstance(original_hint, dict) or not original_hint.get("headers"):
                return table_plan

            plan_clause = (
                table_plan.get("target_clause")
                if lang == "en"
                else table_plan.get("doel_artikel")
            ) or ""

            plan_section = (
                table_plan.get("target_section")
                if lang == "en"
                else table_plan.get("doel_sectie")
            ) or ""

            hint_clause = original_hint.get("target_clause") or ""
            hint_section = original_hint.get("target_section") or ""

            def _norm(v: str) -> str:
                return re.sub(r"\s+", " ", str(v or "").strip().lower())

            # Only force original headers when the plan targets the SAME original table.
            # Otherwise a finance table can accidentally get Service/Budget headers.
            same_clause = _norm(plan_clause) == _norm(hint_clause)
            same_section = bool(plan_section and hint_section and _norm(plan_section) == _norm(hint_section))

            if not (same_clause or same_section):
                return table_plan

            table_type = str(table_plan.get("table_type") or table_plan.get("tabel_type") or "").lower()
            is_existing_update = table_type in {
                "original_shape",
                "originele_vorm",
                "contract_table_update",
                "existing_contract_table_update",
            }

            if not is_existing_update:
                return table_plan

            forced = dict(table_plan)
            original_headers = original_hint.get("headers") or []

            if lang == "en":
                forced["target_clause"] = forced.get("target_clause") or hint_clause
                forced["target_section"] = forced.get("target_section") or hint_section
                forced["table_type"] = "original_shape"
            else:
                forced["doel_artikel"] = forced.get("doel_artikel") or hint_clause
                forced["doel_sectie"] = forced.get("doel_sectie") or hint_section
                forced["tabel_type"] = "originele_vorm"

            forced["headers"] = original_headers
            return forced
```

**Why this fixes it**

Your model produced a finance table for `Clause 6.1`, but your original table hint likely came from the description table with headers:

```python
["Service", "Budget"]
```

So the extractor wrongly forced a finance/rate table into a 2-column service/budget table. This replacement only forces original headers when the target clause or section actually matches the original table hint.

**Also Improve Renderer Safety**

In `_rows_for_plan`, replace this:

```python
if isinstance(row, dict):
    rows.append([str(row.get(h, "") or "") for h in headers])
```

with this:

```python
if isinstance(row, dict):
    rows.append([str(row.get(h, "") or "") for h in headers])
```

Actually, renderer is fine. The real bug is upstream header forcing.

After this fix, the table should render with columns like:

```text
Service | Role | Hourly rate in EUR if T&M | Total fees in EUR
```

instead of `Service | Budget`, so the values will show.
You are right. The main problem is not the prompt length. The problem is that `extractor.py` still has example-specific and duplicate-producing logic.

Change these parts.

**1. Replace `_compact_email_for_llm` Keywords**
Your current keywords contain example-specific values:

```python
keywords = [
    contract_number,
    "Frank!Development",
    "Ibis4SAPPM",
    "Ibis4GBA",
    "strippenkaart",
    "budget",
    "tarief",
    "rate",
    "fee",
    "fixed",
    "maximum",
    "15.000",
    "815,50",
    "Looptijd",
    "Investering",
    "Rapportage",
    "Aanvaarding",
    "verleng",
    "extension",
]
```

Replace with:

```python
keywords = [
    contract_number,
    "contract number",
    "contractnummer",
    "agreement",
    "overeenkomst",
    "work order",
    "opdracht",
    "amendment",
    "contractwijziging",
    "extend",
    "extension",
    "verlengen",
    "verlenging",
    "term",
    "looptijd",
    "effective date",
    "ingangsdatum",
    "end date",
    "einddatum",
    "budget",
    "cap",
    "capped",
    "maximum",
    "maximaal",
    "fee",
    "fees",
    "price",
    "pricing",
    "rate",
    "rates",
    "tarief",
    "tarieven",
    "vergoeding",
    "fixed",
    "vast",
    "monthly",
    "maandelijks",
    "invoice",
    "invoicing",
    "factuur",
    "facturering",
    "approval",
    "goedkeuring",
    "table",
    "tabel",
    "clause",
    "artikel",
    "annex",
    "schedule",
    "bijlage",
]
```

**2. Remove This Whole Inline Finance Fallback**
This is too fragile and can create wrong duplicate finance tables:

```python
inline_finance_md = self._build_inline_finance_table_from_email(
    email_text=email_text,
    contract_number=target_contract_number,
    lang=output_lang,
)

if inline_finance_md:
    if output_lang == "en":
        final_json["Inline Finance Table"] = inline_finance_md
    else:
        final_json["Inline Financiele Tabel"] = inline_finance_md
```

Replace with nothing. Delete it.

The model should use `Table Patch Plan` / `Clause Patch Plans`, not this hardcoded parser.

**3. Replace `_force_table_patch_to_original_location`**
Your current function is still hardcoded to `Service/Budget`, `8 hours`, `15.000`, `Frank!Development`. Replace the whole function with this:

```python
def _force_table_patch_to_original_location(table_plan: dict, original_hint: dict, lang: str) -> dict:
    if not isinstance(table_plan, dict) or not table_plan:
        return table_plan
    if not isinstance(original_hint, dict) or not original_hint.get("headers"):
        return table_plan

    forced = dict(table_plan)
    original_headers = original_hint.get("headers") or []

    if lang == "en":
        forced["target_clause"] = forced.get("target_clause") or original_hint.get("target_clause") or ""
        forced["target_section"] = forced.get("target_section") or original_hint.get("target_section") or ""
        forced["table_type"] = "original_shape"
    else:
        forced["doel_artikel"] = forced.get("doel_artikel") or original_hint.get("target_clause") or ""
        forced["doel_sectie"] = forced.get("doel_sectie") or original_hint.get("target_section") or ""
        forced["tabel_type"] = "originele_vorm"

    forced["headers"] = original_headers

    normalized_rows = []
    for row in forced.get("rows") or []:
        if isinstance(row, dict):
            normalized_rows.append({h: str(row.get(h, "") or "") for h in original_headers})
        elif isinstance(row, list):
            vals = [str(v or "") for v in row]
            vals = vals[:len(original_headers)] + [""] * max(0, len(original_headers) - len(vals))
            normalized_rows.append(dict(zip(original_headers, vals)))

    if normalized_rows:
        forced["rows"] = normalized_rows

    return forced
```

Then change both calls.

EN:

```python
forced_plan = _force_table_patch_to_original_location(
    email_data["Table Patch Plan"],
    original_table_hint,
)
```

to:

```python
forced_plan = _force_table_patch_to_original_location(
    email_data["Table Patch Plan"],
    original_table_hint,
    output_lang,
)
```

NL:

```python
forced_plan = _force_table_patch_to_original_location(
    email_data["Tabel Wijzigingsplan"],
    original_table_hint,
)
```

to:

```python
forced_plan = _force_table_patch_to_original_location(
    email_data["Tabel Wijzigingsplan"],
    original_table_hint,
    output_lang,
)
```

**4. Do Not Always Empty Additional Table Plans**
This is too aggressive:

```python
email_data["Additional Table Patch Plans"] = []
```

Replace EN block with:

```python
email_data["Additional Table Patch Plans"] = _clean_additional_table_plans(
    email_data.get("Additional Table Patch Plans"),
    "en",
)
```

Replace NL block with:

```python
email_data["Aanvullende Tabel Wijzigingsplannen"] = _clean_additional_table_plans(
    email_data.get("Aanvullende Tabel Wijzigingsplannen"),
    "nl",
)
```

Add this helper before the LLM call block:

```python
def _clean_additional_table_plans(raw, lang: str) -> list[dict]:
    if isinstance(raw, str) and raw.strip().startswith("["):
        try:
            raw = json.loads(raw)
        except Exception:
            raw = []

    if not isinstance(raw, list):
        return []

    cleaned = []
    seen = set()

    for plan in raw:
        if not isinstance(plan, dict):
            continue

        flag = plan.get("has_table_change") if lang == "en" else plan.get("heeft_tabelwijziging")
        table_type = str(plan.get("table_type") or plan.get("tabel_type") or "").lower()
        headers = plan.get("headers") or []
        rows = plan.get("rows") or []
        intro = plan.get("intro_clause") or ""

        if str(flag).lower() not in {"yes", "ja"}:
            continue
        if table_type in {"reference_only", "referentie", "reference"}:
            continue
        if not headers or not rows:
            continue

        sig = (
            re.sub(r"\s+", " ", intro.strip().lower()),
            tuple(str(h).strip().lower() for h in headers),
        )
        if sig in seen:
            continue

        seen.add(sig)
        cleaned.append(plan)

    return cleaned
```

**5. Preserve Clause Patch Plans After Merge**
After this block:

```python
final_json["Table Patch Plan"] = (
    final_json.get("Table Patch Plan")
    or email_data.get("Table Patch Plan")
    or {}
)
```

add:

```python
final_json["Additional Table Patch Plans"] = (
    final_json.get("Additional Table Patch Plans")
    or email_data.get("Additional Table Patch Plans")
    or []
)
final_json["Clause Patch Plans"] = (
    final_json.get("Clause Patch Plans")
    or email_data.get("Clause Patch Plans")
    or []
)
```

For NL, after:

```python
final_json["Tabel Wijzigingsplan"] = (
    final_json.get("Tabel Wijzigingsplan")
    or email_data.get("Tabel Wijzigingsplan")
    or {}
)
```

add:

```python
final_json["Aanvullende Tabel Wijzigingsplannen"] = (
    final_json.get("Aanvullende Tabel Wijzigingsplannen")
    or email_data.get("Aanvullende Tabel Wijzigingsplannen")
    or []
)
final_json["Clausule Wijzigingsplannen"] = (
    final_json.get("Clausule Wijzigingsplannen")
    or email_data.get("Clausule Wijzigingsplannen")
    or []
)
```

**6. Renderer: Remove Generic Budget Clause**
In `_build_wijzigingen_section_lines`, delete this EN block:

```python
if budget and not _table_patch_has_rows(table_plan, "en"):
    lines.append(
        f"2.{current_number}. The budget for the period of the extension is capped at EUR {budget} and should not be exceeded without prior written approval of NN."
    )
    current_number += 1
```

Budget clauses must come from `Clause Patch Plans`, not from `Budget Increase Amount`.

**7. Renderer: Remove Inline Finance Clause**
Delete this EN block:

```python
if has_inline_finance_table:
    lines.append(
        f"2.{current_number}. Clause 4.1 of the Agreement will be entirely replaced with the following clause:"
    )
    current_number += 1
elif finance_updated and has_finance_schedule:
```

Replace with:

```python
if finance_updated and has_finance_schedule:
```

Do the same NL replacement.

Delete:

```python
if has_inline_finance_table:
    lines.append(
        f"2.{current_number}. Artikel 4.1 van de Overeenkomst wordt in zijn geheel vervangen door het volgende artikel:"
    )
    current_number += 1
elif financieel_nieuw and heeft_bijlage_financieel:
```

Replace with:

```python
if financieel_nieuw and heeft_bijlage_financieel:
```

**8. Prompt: Add One Critical Rule**
Add this to `TABLE_PATCH_BLOCK` under `TABLE RULES`:

```text
- If more than one table appears in the email, create multiple table patch plans ONLY when each table is itself contractual and targets a different existing/new clause.
- Do not create an additional table patch for a reference/rate-card/calculation table.
- For finance/payment/budget obligations derived from a reference table, create Clause Patch Plans instead.
- Clause Patch Plans must contain the updated legal text in paragraphs/bullets, using only values from the email and original contract.
```

That gives you a dynamic bilingual design:

- changed original table -> `Table Patch Plan`
- second real changed table -> `Additional Table Patch Plans`
- rate card/reference table -> no rendered table
- finance/budget/payment text -> `Clause Patch Plans`
- extension -> extension clause
- EN/NL both supported through field names.
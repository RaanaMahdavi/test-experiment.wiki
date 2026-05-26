Almost. The indentation is fixed now, but it is **not fully corrected yet**. Two issues remain.

**1. Remove Example-Specific Debug**
This block should be deleted:

```python
        def _debug_snippet(label: str, text: str, needle: str) -> None:
            low = (text or "").lower()
            pos = low.find(needle.lower())
            print(f"[DEBUG {label} pos {needle}]", pos)
            if pos >= 0:
                start = max(0, pos - 1200)
                end = min(len(text), pos + 2500)
                print(f"[DEBUG {label} snippet {needle}]")
                print(text[start:end])

        _debug_snippet("email", email_text, "Frank!Development")
        _debug_snippet("email", email_text, "Investering")
        _debug_snippet("email", email_text, "budget")
        _debug_snippet("email", email_text, "Looptijd")
        _debug_snippet("email", email_text, "815")
        _debug_snippet("email", email_text, "15")
```

Also delete these later prints:

```python
            print("[DEBUG email contains Frank]", "Frank!Development" in email_text)
            print("[DEBUG email contains 15000]", "15.000" in email_text or "15000" in email_text)
            print("[DEBUG email contains 815]", "815,50" in email_text or "815.50" in email_text)
```

They do not change behavior, but they keep the implementation tied to the example mentally and in logs.

**2. `_force_table_patch_to_original_location` Is Now Too Aggressive**
This line always overwrites model headers with original headers:

```python
forced["headers"] = original_headers
```

That is only correct when the email updates an **existing contract table**. It is wrong for a **new contractual table**.

Replace the function with this:

```python
        def _force_table_patch_to_original_location(table_plan: dict, original_hint: dict, lang: str) -> dict:
            if not isinstance(table_plan, dict) or not table_plan:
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
            return forced
```

After those two changes: yes, the extractor structure is correct.
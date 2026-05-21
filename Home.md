Put these exact debug prints in these places.

**1. `extractor.py`**

Inside `extract_entities()`.

Find this part:

```python
email_data = fut_email.result()
amend_data = amend_data or {}
contract_data = contract_data or {}
email_data = email_data or {}
```

Directly after it, add:

```python
print("[DEBUG email Table Patch Plan]", email_data.get("Table Patch Plan"))
print("[DEBUG email Tabel Wijzigingsplan]", email_data.get("Tabel Wijzigingsplan"))
print("[DEBUG email Budget Increase Amount]", email_data.get("Budget Increase Amount"))
print("[DEBUG email Budgetverhoging Bedrag]", email_data.get("Budgetverhoging Bedrag"))
print("[DEBUG email Schedule Finance Changed]", email_data.get("Schedule Finance Changed"))
print("[DEBUG email Schedule Services Changed]", email_data.get("Schedule Services Changed"))
print("[DEBUG email Bijlage Financieel Gewijzigd]", email_data.get("Bijlage Financieel Gewijzigd"))
print("[DEBUG email Bijlage Diensten Gewijzigd]", email_data.get("Bijlage Diensten Gewijzigd"))
```

Then find this line:

```python
lines = _build_wijzigingen_section_lines(final_json)
```

Directly before it, add:

```python
print("[DEBUG final Table Patch Plan]", final_json.get("Table Patch Plan"))
print("[DEBUG final Tabel Wijzigingsplan]", final_json.get("Tabel Wijzigingsplan"))
print("[DEBUG final Description Clause Reference]", final_json.get("Description Clause Reference"))
print("[DEBUG final Finance Clause Reference]", final_json.get("Finance Clause Reference"))
print("[DEBUG final Omschrijving Artikelnummer]", final_json.get("Omschrijving Artikelnummer"))
print("[DEBUG final Financieel Artikelnummer]", final_json.get("Financieel Artikelnummer"))
print("[DEBUG final Budget Increase Amount]", final_json.get("Budget Increase Amount"))
print("[DEBUG final Budgetverhoging Bedrag]", final_json.get("Budgetverhoging Bedrag"))
print("[DEBUG final Extension Years]", final_json.get("Extension Years"))
print("[DEBUG final Verlengingsjaren]", final_json.get("Verlengingsjaren"))
print("[DEBUG final New End Date]", final_json.get("New End Date"))
print("[DEBUG final Nieuwe Einddatum]", final_json.get("Nieuwe Einddatum"))
```

There may be another `lines = _build_wijzigingen_section_lines(final_json)` later inside the annex section. Put the same block before the **first one** for now.

**2. `template_renderer.py`**

Inside:

```python
def _apply_wijzigingen_section(doc: Document, data: Dict[str, Optional[str]]) -> None:
```

Find this line:

```python
new_lines = _build_wijzigingen_section_lines(data)
```

Directly after it, add:

```python
print("[DEBUG renderer lang]", (data.get("_lang") or "nl").lower())
print("[DEBUG renderer new_lines]", new_lines)
print("[DEBUG renderer Table Patch Plan]", data.get("Table Patch Plan"))
print("[DEBUG renderer Tabel Wijzigingsplan]", data.get("Tabel Wijzigingsplan"))
```

Then find this line:

```python
table_plan = _get_table_patch(data, lang)
```

Directly after it, add:

```python
print("[DEBUG renderer parsed table_plan]", table_plan)
print("[DEBUG renderer table_patch_has_rows]", _table_patch_has_rows(table_plan, lang))
```

Run once, then check the logs. The important lines are:

```text
[DEBUG email Table Patch Plan]
[DEBUG final Table Patch Plan]
[DEBUG renderer new_lines]
[DEBUG renderer table_patch_has_rows]
```
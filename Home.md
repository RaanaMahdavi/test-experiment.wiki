Not fully correct. Two issues:

1. You added `summary_label_map`, but you are not using it in the contract summary display.
2. You accidentally reused summary keys for requested email changes, so requested changes may disappear or show the wrong fields.

Change these parts.

**1. Contract summary display**

Change this:

```python
st.markdown(f"**📘 {field}**")
```

to this:

```python
st.markdown(f"**{summary_label_map.get(field, field)}**")
```

---

**2. Requested changes block**

Delete this duplicated block under `Requested changes from the email`:

```python
summary_label_map = {
    "Bijlage Algemene Samenvatting": "Algemene Samenvatting",
    "Bijlage Financieel Samenvatting": "Financieel Samenvatting",
    "General Annex Summary": "General Summary",
    "Schedule Finance Summary": "Finance Summary",
    "Algemene Samenvatting": "Algemene Samenvatting",
    "Financieel Samenvatting": "Financieel Samenvatting",
    "General Summary": "General Summary",
    "Financial Summary": "Finance Summary",
}

preferred_overview_order = list(summary_label_map.keys())

change_items = _ordered_items(requested_changes, preferred_overview_order)
```

Replace it with this:

```python
preferred_change_order = [
    "Bijlage Financieel Pricing Gewijzigd",
    "Bijlage Financieel Implementatie Gewijzigd",
    "Bijlage Financieel Facturering Gewijzigd",
    "Bijlage Financieel Indexatie Gewijzigd",
    "Bijlage Governance & Communicatie Gewijzigd",
    "Gewijzigde Bijlagen",
    "Schedule Finance Pricing Changed",
    "Schedule Finance Implementation Changed",
    "Schedule Finance Billing Changed",
    "Schedule Finance Indexation Changed",
    "Schedule Governance & Communication Changed",
    "Schedule Services Changed",
]

change_items = _ordered_items(requested_changes, preferred_change_order)
```

---

After this:
- `General Annex Summary` displays as `General Summary`.
- `Bijlage Algemene Samenvatting` displays as `Algemene Samenvatting`.
- Requested changes still show actual change fields.
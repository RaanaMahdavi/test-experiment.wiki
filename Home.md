In the **Requested changes from the email** section, change this:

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

to this:

```python
change_label_map = {
    "Bijlage Diensten Gewijzigd": "Diensten Gewijzigd",
    "Bijlage Financieel Pricing Gewijzigd": "Financieel Pricing Gewijzigd",
    "Bijlage Financieel Implementatie Gewijzigd": "Financieel Implementatie Gewijzigd",
    "Bijlage Financieel Facturering Gewijzigd": "Financieel Facturering Gewijzigd",
    "Bijlage Financieel Indexatie Gewijzigd": "Financieel Indexatie Gewijzigd",
    "Bijlage Governance & Communicatie Gewijzigd": "Governance & Communicatie Gewijzigd",

    "Schedule Services Changed": "Services Changed",
    "Schedule Finance Pricing Changed": "Finance Pricing Changed",
    "Schedule Finance Implementation Changed": "Finance Implementation Changed",
    "Schedule Finance Billing Changed": "Finance Billing Changed",
    "Schedule Finance Indexation Changed": "Finance Indexation Changed",
    "Schedule Governance & Communication Changed": "Governance & Communication Changed",
}

preferred_change_order = list(change_label_map.keys()) + [
    "Gewijzigde Bijlagen",
]

change_items = _ordered_items(requested_changes, preferred_change_order)
```

Then in the display loop, change this:

```python
st.markdown(f"**📘 {field}**")
```

or this:

```python
st.markdown(f"**{field}**")
```

to this:

```python
st.markdown(f"**{change_label_map.get(field, field)}**")
```
Change your `preferred_overview_order` block.

From this:

```python
preferred_overview_order = [
    "Bijlage Algemene Samenvatting",
    "Bijlage Financieel Samenvatting",
    "General Annex Summary",
    "Schedule Finance Summary",
    "Algemene Samenvatting",
    "Financieel Samenvatting",
    "General Summary",
    "Financial Summary",
]
```

to this:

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
```

Then in the summary display loop, change this:

```python
st.markdown(f"**📘 {field}**")
```

to this:

```python
st.markdown(f"**{summary_label_map.get(field, field)}**")
```

That keeps the backend keys the same, but shows clean labels in the UI:

```text
General Summary
Finance Summary
Algemene Samenvatting
Financieel Samenvatting
```
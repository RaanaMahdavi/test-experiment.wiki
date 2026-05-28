Do these 3 changes.

**1. Change `HIDDEN_KEYS`**

Add these two keys:

```python
"Changes Summary",
"Wijzigingen",
```

So this part:

```python
"Heeft Bijlage Software as a Service",
"Heeft Bijlage Implementatiediensten",
```

becomes:

```python
"Heeft Bijlage Software as a Service",
"Heeft Bijlage Implementatiediensten",
"Changes Summary",
"Wijzigingen",
```

---

**2. Change `_is_annex_text_key()`**

Change this:

```python
        or "wijzigingsplan" in kl
        # or "changes summary" in kl
        # or "wijzigingen" in kl
```

to this:

```python
        or "wijzigingsplan" in kl
        or "changes summary" in kl
        or "wijzigingen" in kl
```

---

**3. Replace the summaries block**

Change this:

```python
summaries = get_section_dict(bundle, "summaries")
if not summaries:
    summaries = {k: v for k, v in entities.items() if "samenvatting" in k.lower() or "summary" in k.lower()}

preferred_overview_order = [
    "Algemene Samenvatting",
    "Financieel Samenvatting",
    "General Summary",
    "Financial Summary",
]

summary_items = _ordered_items(summaries, preferred_overview_order)
```

to this:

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

summaries = {
    k: entities.get(k)
    for k in preferred_overview_order
    if not _is_empty_value(entities.get(k))
}

summary_items = _ordered_items(summaries, preferred_overview_order)
```

This stops `Changes Summary` and `Wijzigingen` from appearing in the contract overview.
Change these parts in `app.py`.

**1. Replace summary section**

Change this:

```python
st.subheader("📘 Contract overview & Summary")
summaries = get_section_dict(bundle, "summaries")
if not summaries:
    summaries = {k: v for k, v in entities.items() if "samenvatting" in k.lower() or "summary" in k.lower()}

preferred_overview_order = [
    "Bijlage Algemene Samenvatting",
    "Bijlage Financieel Samenvatting",
    "General Summary",
    "Financial Summary",
]

summary_items = _ordered_items(summaries, preferred_overview_order)
```

to this:

```python
st.markdown('<div class="section-title">Contract overview & summary</div>', unsafe_allow_html=True)

allowed_summary_keys = [
    "Bijlage Algemene Samenvatting",
    "Bijlage Financieel Samenvatting",
    "General Annex Summary",
    "Schedule Finance Summary",
    "General Summary",
    "Financial Summary",
]

summaries = {
    k: entities.get(k)
    for k in allowed_summary_keys
    if not _is_empty_value(entities.get(k))
}

summary_items = _ordered_items(summaries, allowed_summary_keys)
```

This removes `Changes Summary` from the overview.

**2. Replace summary expander labels**

Change this:

```python
with st.expander("📄 View contract summaries", expanded=False):
    for field, text in summary_items:
        if not _is_empty_value(text):
            st.markdown(f"**📘 {field}**")
```

to this:

```python
with st.expander("View contract summaries", expanded=False):
    for field, text in summary_items:
        if not _is_empty_value(text):
            st.markdown(f"**{field}**")
```

**3. Replace requested changes title**

Change this:

```python
st.subheader("📝 Requested changes from the email (per annex)")
```

to this:

```python
st.markdown('<div class="section-title">Requested changes from the email</div>', unsafe_allow_html=True)
```

**4. Replace requested changes expander labels**

Change this:

```python
with st.expander("📄 View Email-Requested Contract Changes (Annexes)", expanded=False):
    for field, text in change_items:
        if not _is_empty_value(text):
            st.markdown(f"**📘 {field}**")
```

to this:

```python
with st.expander("View requested email changes", expanded=False):
    for field, text in change_items:
        if not _is_empty_value(text):
            st.markdown(f"**{field}**")
```

**5. Add cleaner professional section styling**

Inside your existing `st.markdown("""<style> ... </style>""")`, add this before `</style>`:

```css
.section-title {
    font-size: 22px;
    font-weight: 700;
    color: #111827;
    padding: 14px 0 8px 0;
    border-bottom: 1px solid #E5E7EB;
    margin: 18px 0 12px 0;
}

div[data-testid="stExpander"] {
    background: #FFFFFF;
    border: 1px solid #E5E7EB;
    border-radius: 8px;
    box-shadow: 0 1px 3px rgba(15, 23, 42, 0.06);
}

div[data-testid="stExpander"] summary {
    font-weight: 600;
    color: #111827;
}
```

That gives you a cleaner professional card/section look without childish symbols.
Do these exact changes.

**1. In `_ensure_state()`, change `defaults`**

Change this:

```python
"file_names": {"pdf": None, "msg": None, "previous": None},
```

to this:

```python
"file_names": {"pdf": None, "msg": None, "previous": None},
"show_summaries": False,
"show_requested_changes": False,
```

---

**2. Replace your button CSS**

Change this whole block:

```css
.stButton button { background-color: #FF6600 !important; color: white !important; border-radius: 6px; padding: 0.5em 1.2em; font-weight: 600; border: none; }
.stButton button:hover { background-color: #E65C00 !important; }
```

to this:

```css
.stButton button {
    min-height: 54px;
    font-size: 15px !important;
    font-weight: 700 !important;
    border-radius: 8px !important;
    background: #FFFFFF !important;
    color: #111827 !important;
    border: 1px solid #C9CED8 !important;
    box-shadow: 0 3px 10px rgba(15, 23, 42, 0.08);
}

.stButton button:hover {
    border-color: #FF6600 !important;
    color: #FF6600 !important;
    background: #FFF7F0 !important;
}
```

Also delete this duplicated block because it conflicts:

```css
div.stButton > button {
    min-height: 52px;
    font-size: 16px !important;
    font-weight: 700 !important;
    border-radius: 8px !important;
    background: #FFFFFF !important;
    color: #111827 !important;
    border: 1px solid #C9CED8 !important;
    box-shadow: 0 2px 6px rgba(15, 23, 42, 0.08);
}

div.stButton > button:hover {
    border-color: #FF6600 !important;
    color: #FF6600 !important;
    background: #FFF7F0 !important;
}
```

---

**3. Replace your summary section**

Change from this:

```python
allowed_summary_keys = [
    "Algemene Samenvatting",
    "Financieel Samenvatting",
    "General Summary",
    "Finance Summary",
    "General Summary",
    "Financial Summary",
]
```

to this:

```python
allowed_summary_keys = [
    "Bijlage Algemene Samenvatting",
    "Bijlage Financieel Samenvatting",
    "General Annex Summary",
    "Schedule Finance Summary",
]
```

---

**4. Replace the summary expander block**

Change this:

```python
if not summary_items:
    st.info("No contract summaries detected.")
else:
    with st.expander("View contract summaries", expanded=False):
        for field, text in summary_items:
            if not _is_empty_value(text):
                st.markdown(f"**{field}**")
                if isinstance(text, (dict, list)):
                    st.json(text)
                else:
                    st.write(text)
                st.markdown("---")
```

to this:

```python
if not summary_items:
    st.info("No contract summaries detected.")
else:
    if st.button("View contract summaries", use_container_width=True):
        st.session_state.show_summaries = not st.session_state.show_summaries

    if st.session_state.show_summaries:
        st.markdown('<div class="panel-card">', unsafe_allow_html=True)
        for field, text in summary_items:
            if not _is_empty_value(text):
                st.markdown(f'<div class="panel-field">{field}</div>', unsafe_allow_html=True)
                if isinstance(text, (dict, list)):
                    st.json(text)
                else:
                    st.markdown(f'<div class="panel-text">{text}</div>', unsafe_allow_html=True)
        st.markdown("</div>", unsafe_allow_html=True)
```

---

**5. Replace requested changes title**

Change this:

```python
st.markdown('<div class="section-title">Requested changes from the email</div>', unsafe_allow_html=True)
```

to this:

```python
st.markdown(
    """
    <div class="executive-section">
        <div class="executive-title">Requested changes from the email</div>
        <div class="executive-subtitle">Detected amendment instructions from the source email.</div>
    </div>
    """,
    unsafe_allow_html=True,
)
```

---

**6. Replace requested changes expander block**

Change this:

```python
if not change_items:
    st.info("No requested changes detected in the email.")
else:
    with st.expander("View requested email changes", expanded=False):
        for field, text in change_items:
            if not _is_empty_value(text):
                st.markdown(f"**{field}**")
                if isinstance(text, (dict, list)):
                    st.json(text)
                else:
                    st.write(text)
                st.markdown("---")
```

to this:

```python
if not change_items:
    st.info("No requested changes detected in the email.")
else:
    if st.button("View requested email changes", use_container_width=True):
        st.session_state.show_requested_changes = not st.session_state.show_requested_changes

    if st.session_state.show_requested_changes:
        st.markdown('<div class="panel-card">', unsafe_allow_html=True)
        for field, text in change_items:
            if not _is_empty_value(text):
                st.markdown(f'<div class="panel-field">{field}</div>', unsafe_allow_html=True)
                if isinstance(text, (dict, list)):
                    st.json(text)
                else:
                    st.markdown(f'<div class="panel-text">{text}</div>', unsafe_allow_html=True)
        st.markdown("</div>", unsafe_allow_html=True)
```

---

**7. Remove emojis from visible labels**

Change these:

```python
st.subheader("💬 Ask a question about the documents")
st.subheader("✅ Validate Template Placeholders")
st.subheader("2️⃣ Edit selected fields")
st.subheader("3️⃣ Generate and review amendment")
```

to:

```python
st.subheader("Ask a question about the documents")
st.subheader("Validate template placeholders")
st.subheader("Edit selected fields")
st.subheader("Generate and review amendment")
```

Change:

```python
if colA.button("📄 Generate Amendment"):
```

to:

```python
if colA.button("Generate Amendment"):
```

Change:

```python
if colB.button("↩️ Start over"):
```

to:

```python
if colB.button("Start over"):
```

Change:

```python
st.download_button("📥 Download Contract Amendment (PDF)",
```

to:

```python
st.download_button("Download Contract Amendment (PDF)",
```

Change:

```python
st.download_button("📥 Download Contract Amendment (Word)",
```

to:

```python
st.download_button("Download Contract Amendment (Word)",
```
Yes. For management-team UI, stop using `st.expander()` as the main interaction. Use large executive action buttons that open clean panels.

### 1. Add CSS

In your existing `<style>` block, add this before `</style>`:

```css
.executive-section {
    margin-top: 34px;
    padding-top: 18px;
    border-top: 1px solid #D9DEE7;
}

.executive-title {
    font-size: 26px;
    font-weight: 750;
    color: #111827;
    margin-bottom: 14px;
}

.executive-subtitle {
    font-size: 14px;
    color: #6B7280;
    margin-bottom: 16px;
}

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

.panel-card {
    background: #FFFFFF;
    border: 1px solid #E1E5EC;
    border-radius: 10px;
    padding: 20px 24px;
    margin-top: 14px;
    box-shadow: 0 4px 14px rgba(15, 23, 42, 0.06);
}

.panel-field {
    font-size: 13px;
    font-weight: 700;
    color: #374151;
    margin-top: 14px;
    margin-bottom: 6px;
}

.panel-text {
    font-size: 14px;
    color: #111827;
    line-height: 1.55;
}
```

### 2. Replace Contract Overview Section

Change this:

```python
st.subheader("📘 Contract overview & Summary")
```

to this:

```python
st.markdown(
    """
    <div class="executive-section">
        <div class="executive-title">Contract overview and summary</div>
        <div class="executive-subtitle">Key contract context prepared for review.</div>
    </div>
    """,
    unsafe_allow_html=True,
)
```

Then change this:

```python
with st.expander("📄 View contract summaries", expanded=False):
```

to this:

```python
if st.button("View contract summaries", use_container_width=True):
    st.session_state.show_summaries = not st.session_state.get("show_summaries", False)

if st.session_state.get("show_summaries", False):
    st.markdown('<div class="panel-card">', unsafe_allow_html=True)
```

And after the summary loop, add:

```python
    st.markdown("</div>", unsafe_allow_html=True)
```

Inside the loop, change:

```python
st.markdown(f"**📘 {field}**")
```

to:

```python
st.markdown(f'<div class="panel-field">{field}</div>', unsafe_allow_html=True)
```

### 3. Replace Requested Changes Section

Change this:

```python
st.subheader("📝 Requested changes from the email (per annex)")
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

Change this:

```python
with st.expander("📄 View Email-Requested Contract Changes (Annexes)", expanded=False):
```

to this:

```python
if st.button("View requested email changes", use_container_width=True):
    st.session_state.show_requested_changes = not st.session_state.get("show_requested_changes", False)

if st.session_state.get("show_requested_changes", False):
    st.markdown('<div class="panel-card">', unsafe_allow_html=True)
```

And after the loop, add:

```python
    st.markdown("</div>", unsafe_allow_html=True)
```

Inside the loop, change:

```python
st.markdown(f"**📘 {field}**")
```

to:

```python
st.markdown(f'<div class="panel-field">{field}</div>', unsafe_allow_html=True)
```

### 4. Remove Emojis From Other Titles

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

Also change buttons:

```python
"📄 Generate Amendment"
"↩️ Start over"
```

to:

```python
"Generate Amendment"
"Start over"
```

This will make the page feel less like a demo and more like an executive review tool.
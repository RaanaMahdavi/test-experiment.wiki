Yes, you can make this much more professional, but first fix one bug.

**Important Bug**
Change this:

```python
change_items = _ordered_items(requested_changes, preferred_overview_order)
```

to this:

```python
change_items = _ordered_items(requested_changes, preferred_change_order)
```

Right now your email section is accidentally using the summary order.

**1. Replace Your CSS Block**
Change this CSS:

```css
.stButton button { background-color: #FF6600 !important; color: white !important; border-radius: 6px; padding: 0.5em 1.2em; font-weight: 600; border: none; }
.stButton button:hover { background-color: #E65C00 !important; }
.metric-card { background-color: #FFFFFF; border-radius: 10px; border: 1px solid #E5E7EB; padding: 12px 14px; box-shadow: 0 2px 4px rgba(15, 23, 42, 0.04); }
```

to this:

```css
.block-container {
    max-width: 1120px;
    padding-top: 3rem;
    padding-bottom: 4rem;
}

.stButton button {
    min-height: 44px;
    background: #FF6600 !important;
    color: #FFFFFF !important;
    border-radius: 8px !important;
    padding: 0.65rem 1.3rem !important;
    font-weight: 700 !important;
    border: 1px solid #FF6600 !important;
    box-shadow: 0 4px 10px rgba(255, 102, 0, 0.22);
}

.stButton button:hover {
    background: #E65C00 !important;
    border-color: #E65C00 !important;
    box-shadow: 0 6px 14px rgba(255, 102, 0, 0.28);
}

.metric-card {
    background: #FFFFFF;
    border-radius: 12px;
    border: 1px solid #E3E7EE;
    padding: 18px 20px;
    box-shadow: 0 8px 24px rgba(15, 23, 42, 0.06);
}
```

Then add this before `</style>`:

```css
.review-card {
    background: #FFFFFF;
    border: 1px solid #E3E7EE;
    border-radius: 14px;
    padding: 22px 24px;
    margin: 22px 0;
    box-shadow: 0 10px 28px rgba(15, 23, 42, 0.07);
}

.section-heading {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 14px;
}

.section-number {
    width: 34px;
    height: 34px;
    border-radius: 10px;
    background: #FF6600;
    color: #FFFFFF;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 15px;
    font-weight: 800;
}

.section-title-text {
    font-size: 22px;
    font-weight: 750;
    color: #111827;
}

.section-subtitle {
    font-size: 13px;
    color: #6B7280;
    margin: -6px 0 14px 46px;
}
```

**2. Add This Helper Function**
Put this after `_ensure_state()`:

```python
def section_header(number: int, title: str, subtitle: str = ""):
    st.markdown(
        f"""
        <div class="section-heading">
            <span class="section-number">{number}</span>
            <span class="section-title-text">{title}</span>
        </div>
        <div class="section-subtitle">{subtitle}</div>
        """,
        unsafe_allow_html=True,
    )
```

**3. Replace Number Emoji Headers**
Change this:

```python
st.subheader("1️⃣ Contract overview & Summary")
```

to this:

```python
st.markdown('<div class="review-card">', unsafe_allow_html=True)
section_header(1, "Contract overview & summary", "Key contract context prepared for review.")
```

Then after its expander block, add:

```python
st.markdown("</div>", unsafe_allow_html=True)
```

Do the same for requested changes.

Change this:

```python
st.subheader("2️⃣ Requested changes from the email")
```

to this:

```python
st.markdown('<div class="review-card">', unsafe_allow_html=True)
section_header(2, "Requested changes from the email", "Detected amendment instructions from the source email.")
```

After its expander block, add:

```python
st.markdown("</div>", unsafe_allow_html=True)
```

For validation, change:

```python
st.subheader("3️⃣ Validate Template Placeholders")
```

to:

```python
st.markdown('<div class="review-card">', unsafe_allow_html=True)
section_header(3, "Validate template placeholders", "Confirm or edit extracted values before generating the amendment.")
```

Then before:

```python
st.markdown("---")
st.subheader("5️⃣ Generate and review amendment")
```

add:

```python
st.markdown("</div>", unsafe_allow_html=True)
```

For generate, change:

```python
st.subheader("5️⃣ Generate and review amendment")
```

to:

```python
st.markdown('<div class="review-card">', unsafe_allow_html=True)
section_header(5, "Generate and review amendment", "Create the final Word and PDF amendment documents.")
```

After the start-over button block, add:

```python
st.markdown("</div>", unsafe_allow_html=True)
```

**4. Remove Remaining Emoji Text**
Change:

```python
with st.expander("📄 View contract summaries", expanded=False):
```

to:

```python
with st.expander("View contract summaries", expanded=False):
```

Change:

```python
with st.expander("📄 View Email-Requested Contract Changes", expanded=False):
```

to:

```python
with st.expander("View requested email changes", expanded=False):
```

This gives you real designed orange number badges, proper cards, shadows, width control, and less default Streamlit feeling.
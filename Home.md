Do these exact changes.

**1. Change page background**

Change this:

```css
.stApp { background-color: #FFF4EA; }
```

to this:

```css
.stApp { background: #F7F4EF; }
```

---

**2. Replace metric card CSS**

Change this:

```css
.metric-card {
    background: #FFFFFF;
    border-radius: 12px;
    border: 1px solid #E3E7EE;
    padding: 18px 20px;
    box-shadow: 0 8px 24px rgba(15, 23, 42, 0.06);
}
.metric-label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.04em; color: #6B7280; }
.metric-value { font-size: 14px; font-weight: 600; color: #111827; }
```

to this:

```css
.metric-card {
    background: #F8FAFC;
    border-radius: 10px;
    border: 1px solid #E5E7EB;
    padding: 16px 18px;
    box-shadow: none;
}

.metric-label {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: #6B7280;
    margin-bottom: 6px;
}

.metric-value {
    font-size: 15px;
    font-weight: 750;
    color: #111827;
    line-height: 1.35;
}
```

---

**3. Add this CSS before `</style>`**

```css
.case-title {
    font-size: 18px;
    font-weight: 750;
    color: #111827;
    margin-bottom: 4px;
}

.case-subtitle {
    font-size: 13px;
    color: #6B7280;
    margin-bottom: 18px;
}

div[data-testid="stVerticalBlockBorderWrapper"] {
    background: #FFFFFF;
    border: 1px solid #E1E6EF;
    border-radius: 16px;
    padding: 24px 26px;
    margin: 24px 0;
    box-shadow: 0 12px 30px rgba(15, 23, 42, 0.08);
}

div[data-testid="stVerticalBlockBorderWrapper"]::before {
    content: "";
    position: absolute;
    left: 0;
    top: 20px;
    bottom: 20px;
    width: 4px;
    border-radius: 0 4px 4px 0;
    background: #FF6600;
}
```

---

**4. Replace your top metric block**

Change this whole block:

```python
col1, col2, col3 = st.columns(3)
with col1:
    st.markdown('<div class="metric-card">', unsafe_allow_html=True)
    st.markdown('<div class="metric-label">CONTRACT NUMBER</div>', unsafe_allow_html=True)
    val = entities.get("Contractnummer") or entities.get("Contract Number") or "—"
    st.markdown(f'<div class="metric-value">{val}</div>', unsafe_allow_html=True)
    st.markdown("</div>", unsafe_allow_html=True)

with col2:
    st.markdown('<div class="metric-card">', unsafe_allow_html=True)
    st.markdown('<div class="metric-label">TITLE</div>', unsafe_allow_html=True)
    val = entities.get("Titel Overeenkomst") or entities.get("Agreement Title") or "—"
    st.markdown(f'<div class="metric-value">{val}</div>', unsafe_allow_html=True)
    st.markdown("</div>", unsafe_allow_html=True)

with col3:
    st.markdown('<div class="metric-card">', unsafe_allow_html=True)
    st.markdown('<div class="metric-label">TERM</div>', unsafe_allow_html=True)
    start = entities.get("Startdatum") or entities.get("Start Date") or "?"
    end = entities.get("Einddatum") or entities.get("End Date") or "?"
    st.markdown(f'<div class="metric-value">{start} → {end}</div>', unsafe_allow_html=True)
    st.markdown("</div>", unsafe_allow_html=True)

st.markdown("---")
```

to this:

```python
with st.container(border=True):
    st.markdown('<div class="case-title">Case overview</div>', unsafe_allow_html=True)
    st.markdown(
        '<div class="case-subtitle">Core contract metadata extracted from the uploaded documents.</div>',
        unsafe_allow_html=True,
    )

    col1, col2, col3 = st.columns(3)

    with col1:
        st.markdown('<div class="metric-card">', unsafe_allow_html=True)
        st.markdown('<div class="metric-label">Contract number</div>', unsafe_allow_html=True)
        val = entities.get("Contractnummer") or entities.get("Contract Number") or "-"
        st.markdown(f'<div class="metric-value">{val}</div>', unsafe_allow_html=True)
        st.markdown("</div>", unsafe_allow_html=True)

    with col2:
        st.markdown('<div class="metric-card">', unsafe_allow_html=True)
        st.markdown('<div class="metric-label">Title</div>', unsafe_allow_html=True)
        val = entities.get("Titel Overeenkomst") or entities.get("Agreement Title") or "-"
        st.markdown(f'<div class="metric-value">{val}</div>', unsafe_allow_html=True)
        st.markdown("</div>", unsafe_allow_html=True)

    with col3:
        st.markdown('<div class="metric-card">', unsafe_allow_html=True)
        st.markdown('<div class="metric-label">Term</div>', unsafe_allow_html=True)
        start = entities.get("Startdatum") or entities.get("Start Date") or "?"
        end = entities.get("Einddatum") or entities.get("End Date") or "?"
        st.markdown(f'<div class="metric-value">{start} → {end}</div>', unsafe_allow_html=True)
        st.markdown("</div>", unsafe_allow_html=True)
```

This puts contract number, title, and term inside a real white card instead of floating above the workflow. It also makes the orange feel intentional instead of decorative.
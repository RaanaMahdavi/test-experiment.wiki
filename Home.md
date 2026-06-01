The sidebar broke because the main content scaling used `100vw - 300px` but the sidebar is still only `230px`, and Streamlit’s sidebar internals are not constrained enough. The logo also becomes too large because `use_column_width=True` lets it fill the sidebar width.

Do these exact changes.

**1. Replace sidebar width CSS**

Change this:

```css
[data-testid="stSidebar"][aria-expanded="true"] {
    width: 230px;
}

[data-testid="stSidebar"][aria-expanded="false"] {
    width: 230px;
    margin-left: -230px;
}
```

to this:

```css
[data-testid="stSidebar"] {
    width: 260px !important;
    min-width: 260px !important;
    max-width: 260px !important;
}

[data-testid="stSidebar"][aria-expanded="true"] {
    width: 260px !important;
}

[data-testid="stSidebar"][aria-expanded="false"] {
    width: 260px !important;
    margin-left: -260px !important;
}

[data-testid="stSidebar"] > div:first-child {
    width: 260px !important;
    padding: 28px 22px !important;
    overflow: hidden;
}
```

---

**2. Replace `.block-container` scaling**

Change this:

```css
.block-container {
    width: calc(100vw - 300px);
    max-width: none;
    padding-top: clamp(2rem, 3vw, 3.5rem);
    padding-left: clamp(2rem, 4vw, 5rem);
    padding-right: clamp(2rem, 4vw, 5rem);
    padding-bottom: 4rem;
}
```

or this:

```css
.block-container {
    width: min(92vw, 1180px);
    max-width: 1180px;
    padding-top: clamp(2rem, 4vw, 4rem);
    padding-bottom: 4rem;
}
```

to this:

```css
.block-container {
    width: calc(100vw - 320px);
    max-width: none;
    padding-top: clamp(2rem, 3vw, 3.5rem);
    padding-left: clamp(2rem, 4vw, 4.5rem);
    padding-right: clamp(2rem, 4vw, 4.5rem);
    padding-bottom: 4rem;
}
```

Then add:

```css
@media (max-width: 900px) {
    [data-testid="stSidebar"] {
        width: 220px !important;
        min-width: 220px !important;
        max-width: 220px !important;
    }

    [data-testid="stSidebar"] > div:first-child {
        width: 220px !important;
        padding: 22px 16px !important;
    }

    .block-container {
        width: 94vw;
        padding-left: 1rem;
        padding-right: 1rem;
    }
}
```

---

**3. Fix the logo size**

Change this:

```python
st.sidebar.image(logo_path, use_column_width=True)
```

to this:

```python
st.sidebar.image(logo_path, width=150)
```

That is the main reason the logo exploded in the bad screenshot.

---

**4. Optional: make sidebar cards smaller**

Add this CSS:

```css
[data-testid="stSidebar"] .stAlert {
    padding: 0.65rem 0.75rem;
    font-size: 12px;
    border-radius: 8px;
}
```

This brings the sidebar back closer to the second screenshot: fixed width, controlled logo, main content wide but not colliding with the sidebar.
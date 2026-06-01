Yes, professionally you should **not use emoji** for orange numbers. Build the orange numbers yourself with CSS. That gives you clean, consistent, management-quality UI.

You add one CSS class, then use HTML where you currently use `st.subheader()`.

**1. Add this CSS inside your `<style>` block**

```css
.section-heading {
    display: flex;
    align-items: center;
    gap: 12px;
    margin: 30px 0 14px 0;
}

.section-number {
    width: 36px;
    height: 36px;
    border-radius: 10px;
    background: #FF6600;
    color: #FFFFFF;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 16px;
    font-weight: 800;
    box-shadow: 0 3px 8px rgba(255, 102, 0, 0.25);
}

.section-heading-text {
    font-size: 24px;
    font-weight: 750;
    color: #111827;
}
```

**2. Replace this**

```python
st.subheader("Contract overview & Summary")
```

**with this**

```python
st.markdown(
    """
    <div class="section-heading">
        <span class="section-number">1</span>
        <span class="section-heading-text">Contract overview & Summary</span>
    </div>
    """,
    unsafe_allow_html=True,
)
```

**3. Use the same pattern for the next sections**

```python
st.markdown(
    """
    <div class="section-heading">
        <span class="section-number">2</span>
        <span class="section-heading-text">Requested changes from the email</span>
    </div>
    """,
    unsafe_allow_html=True,
)
```

```python
st.markdown(
    """
    <div class="section-heading">
        <span class="section-number">3</span>
        <span class="section-heading-text">Ask a question about the documents</span>
    </div>
    """,
    unsafe_allow_html=True,
)
```

That will look much more polished than emoji and you can control the exact orange color.
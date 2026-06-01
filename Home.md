Not fully. You only wrapped section 1 in a card. Sections 2, 3, 4, 5 are still old `st.subheader()` style.

Do these exact changes.

**1. Requested changes section**

Change this:

```python
st.subheader("2️⃣ Requested changes from the email")
```

to this:

```python
st.markdown('<div class="review-card">', unsafe_allow_html=True)
section_header(2, "Requested changes from the email", "Detected amendment instructions from the source email.")
```

Then after this block:

```python
if not change_items:
    st.info("No requested changes detected in the email.")
else:
    with st.expander("📄 View Email-Requested Contract Changes", expanded=False):
        for field, text in change_items:
            if not _is_empty_value(text):
                st.markdown(f"**{change_label_map.get(field, field)}**")
                if isinstance(text, (dict, list)):
                    st.json(text)
                else:
                    st.write(text)
                st.markdown("---")
```

add this:

```python
st.markdown("</div>", unsafe_allow_html=True)
```

---

**2. Ask question section**

Change this:

```python
st.markdown("---")

st.subheader("💬 Ask a question about the documents")
```

to this:

```python
st.markdown('<div class="review-card">', unsafe_allow_html=True)
section_header(3, "Ask a question about the documents", "Ask targeted questions using the uploaded contract and email.")
```

Then after the whole `if st.button("Ask"):` block, add:

```python
st.markdown("</div>", unsafe_allow_html=True)
```

So add it before this:

```python
st.subheader("3️⃣ Validate Template Placeholders")
```

---

**3. Validate section**

Change this:

```python
st.subheader("3️⃣ Validate Template Placeholders")
```

to this:

```python
st.markdown('<div class="review-card">', unsafe_allow_html=True)
section_header(4, "Validate template placeholders", "Confirm values or edit them before generating the amendment.")
```

Then close this card after the edit-fields block.

So after this full block:

```python
if confirm.strip().startswith("No"):
    st.subheader("4️⃣ Edit selected fields")
    all_fields = list(core_entities.keys())
    selected = st.multiselect("Select fields", options=all_fields, default=[])

    if selected:
        with st.form("edit_form"):
            updates = {}
            for field in selected:
                updates[field] = st.text_input(field, str(entities.get(field, "")))
            if st.form_submit_button("Apply"):
                for k, v in updates.items():
                    st.session_state.edited[k] = v
                st.success("Updated.")
                entities = st.session_state.edited
```

add:

```python
st.markdown("</div>", unsafe_allow_html=True)
```

---

**4. Edit selected fields header**

Inside the validation card, change this:

```python
st.subheader("4️⃣ Edit selected fields")
```

to this:

```python
section_header(5, "Edit selected fields", "Update only the fields that need correction.")
```

---

**5. Generate section**

Change this:

```python
st.markdown("---")
st.subheader("5️⃣ Generate and review amendment")
```

to this:

```python
st.markdown('<div class="review-card">', unsafe_allow_html=True)
section_header(6, "Generate and review amendment", "Create the final Word and PDF amendment documents.")
```

Then after this block:

```python
if colB.button("↩️ Start over"):
    reset_flow()
    st.rerun()
```

add:

```python
st.markdown("</div>", unsafe_allow_html=True)
```

---

**6. Remove emoji in expander labels**

Change this:

```python
with st.expander("📄 View contract summaries", expanded=False):
```

to this:

```python
with st.expander("View contract summaries", expanded=False):
```

Change this:

```python
with st.expander("📄 View Email-Requested Contract Changes", expanded=False):
```

to this:

```python
with st.expander("View requested email changes", expanded=False):
```

That will make all sections use the same professional card + orange-number design.
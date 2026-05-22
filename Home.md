Make these two renderer changes.

**1. Keep “Drawn up…” at bottom of page before signatures**

Replace the helper I gave you:

```python
def _force_signatures_to_new_page(doc: Document, data: dict) -> None:
    lang = (data.get("_lang") or "nl").lower()
    supplier_label = "Supplier" if lang == "en" else "Leverancier"

    for table in doc.tables:
        for row in table.rows:
            if len(row.cells) < 2:
                continue

            left = row.cells[0].text.strip()
            right = row.cells[1].text.strip()

            if left == "NN" and right.startswith(supplier_label):
                _insert_page_break_before_element(table._tbl)
                return
```

with this:

```python
def _force_signatures_to_new_page(doc: Document, data: dict) -> None:
    lang = (data.get("_lang") or "nl").lower()
    supplier_label = "Supplier" if lang == "en" else "Leverancier"

    signature_table = None
    for table in doc.tables:
        for row in table.rows:
            if len(row.cells) < 2:
                continue

            left = row.cells[0].text.strip()
            right = row.cells[1].text.strip()

            if left == "NN" and right.startswith(supplier_label):
                signature_table = table
                break
        if signature_table is not None:
            break

    if signature_table is None:
        return

    intro_para = None
    for p in doc.paragraphs:
        txt = (p.text or "").strip().lower()
        if (
            "drawn up and signed by the duly authorized representatives" in txt
            or "aldus opgemaakt en ondertekend" in txt
        ):
            intro_para = p
            break

    # Page break BEFORE the intro paragraph, so intro is the last visible line before signatures.
    if intro_para is not None:
        _insert_page_break_before_element(intro_para._p)
    else:
        _insert_page_break_before_element(signature_table._tbl)
```

This makes the new page start with:

```text
Drawn up and signed by the duly authorized representatives:
[signature table]
```

That is normally what you want. If you literally want “Drawn up…” on the **previous** page and the table alone on the next page, then put the page break before `signature_table._tbl` instead. But legal templates usually keep the intro with the signature block.

**2. Remove blank space between Effective Date and Applicable Law**

Add this helper near the signature/page helpers:

```python
def _tighten_effective_date_spacing(doc: Document) -> None:
    for i, p in enumerate(doc.paragraphs):
        txt = (p.text or "").strip().lower()

        if txt in {"4. effective date", "4 effective date", "effective date"}:
            for j in range(i, min(i + 8, len(doc.paragraphs))):
                pf = doc.paragraphs[j].paragraph_format
                pf.space_before = Pt(0)
                pf.space_after = Pt(2)

        if txt in {"5. applicable law", "5 applicable law", "applicable law"}:
            pf = p.paragraph_format
            pf.space_before = Pt(0)
            pf.space_after = Pt(2)
```

Then in `render_amendment_template`, add it before saving. Replace:

```python
        _apply_nl_signatures(doc, data)
        _apply_en_signatures(doc, data)

        # Insert annexes only for larger / more complex amendments
```

with:

```python
        _apply_nl_signatures(doc, data)
        _apply_en_signatures(doc, data)

        _tighten_effective_date_spacing(doc)

        # Insert annexes only for larger / more complex amendments
```

Also make sure your signature call section is now:

```python
        _force_signatures_to_new_page(doc, data)

        _apply_nl_signatures(doc, data)
        _apply_en_signatures(doc, data)

        _tighten_effective_date_spacing(doc)
```

Not:

```python
        _insert_page_break(doc)
```
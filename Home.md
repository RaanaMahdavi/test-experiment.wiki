At this point the extra blank page is probably **not from annex page breaks anymore**. Your annex page-break duplication is fixed.

The remaining blank page is most likely an **empty paragraph / page break directly before the signature table** in the Word template.

Do this targeted cleanup.

### 1. Add this function before `render_amendment_template()`

```python
def _remove_blank_paragraphs_before_signature_table(doc: Document) -> None:
    signature_table = None

    for table in doc.tables:
        table_text = "\n".join(cell.text for row in table.rows for cell in row.cells)
        low = table_text.lower()

        if (
            ("nn" in low and "supplier" in low)
            or ("nn" in low and "leverancier" in low)
        ):
            signature_table = table
            break

    if signature_table is None:
        return

    tbl_el = signature_table._element
    prev = tbl_el.getprevious()

    while prev is not None and prev.tag == qn("w:p"):
        para = Paragraph(prev, doc)
        text = (para.text or "").strip()

        has_page_break = bool(prev.xpath(".//w:br[@w:type='page']"))

        if text or not has_page_break:
            break

        to_remove = prev
        prev = prev.getprevious()
        to_remove.getparent().remove(to_remove)
```

### 2. Then change this near the end

Change:

```python
_insert_annexes_from_data(doc, data)

doc.save(str(output_path))
```

to:

```python
_insert_annexes_from_data(doc, data)

_remove_blank_paragraphs_before_signature_table(doc)

doc.save(str(output_path))
```

### Why

Your code no longer adds a first annex page break. So if there is still an empty page before signatures, it is almost certainly a page-break paragraph sitting right before the signature table in the template.

This removes only an empty page-break paragraph directly before the signature table. It does not remove normal content or annex breaks.
The blank page is probably **not caused by the signer-fill functions**. It is usually caused by a **leftover page break in the Word template** plus your renderer adding/removing content before it.

In your code, the suspicious part is here:

```python
if annex_number == 1:
    _insert_page_break(doc)
```

inside `_insert_annexes_from_data()`.

If your template already has a page break before the signatures, and your generated content also adds a page break or leaves empty paragraphs, Word can produce one empty page before the signature page.

### What to do

Add a cleanup function that removes duplicate empty page-break paragraphs before saving.

Add this function before `render_amendment_template()`:

```python
def _remove_empty_page_break_paragraphs(doc: Document) -> None:
    """
    Removes paragraphs that contain only a page break and no visible text.
    This helps prevent accidental blank pages before signatures.
    """
    for p in list(doc.paragraphs):
        text = (p.text or "").strip()

        has_page_break = any(
            br.get(qn("w:type")) == "page"
            for run in p.runs
            for br in run._element.xpath(".//w:br")
        )

        if has_page_break and not text:
            _delete_paragraph(p)
```

Then in `render_amendment_template()`, change this:

```python
_insert_annexes_from_data(doc, data)

doc.save(str(output_path))
```

to this:

```python
_insert_annexes_from_data(doc, data)

_remove_empty_page_break_paragraphs(doc)

doc.save(str(output_path))
```

### Why this works

A page break in Word can live inside an otherwise empty paragraph. Visually, that can create a blank page. This cleanup removes only paragraphs that contain:

```text
page break only
no visible text
```

So it should not delete real contract text.

If the blank page still remains after this, then the cause is likely a **section break** in the `.docx` template itself, not the Python renderer. In that case, open the template and check the page before signatures for an extra Page Break / Section Break.
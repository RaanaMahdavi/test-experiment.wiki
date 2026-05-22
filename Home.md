Yes. Make two changes in `template_renderer.py`.

**1. Make explanation under table bullets**

In `_apply_wijzigingen_section`, find this block inside the table notes loop:

```python
                    for note in notes:
                        if not isinstance(note, str) or not note.strip():
                            continue
                        p_note = _insert_paragraph_after(note_anchor, note.strip())
                        apply_calibri_style_to_paragraph(p_note)
                        _normalize_paragraph_text(p_note)
                        note_anchor = p_note
```

Replace it with:

```python
                    for note in notes:
                        if not isinstance(note, str) or not note.strip():
                            continue

                        p_note = _insert_paragraph_after(note_anchor, note.strip())
                        try:
                            p_note.style = "List Bullet"
                        except Exception:
                            p_note.text = "• " + note.strip()

                        apply_calibri_style_to_paragraph(p_note)
                        _normalize_paragraph_text(p_note)
                        note_anchor = p_note
```

This makes `notes_after_table` / `notities_na_tabel` render as bullets.

**2. Force signatures to start at top of new page**

Add these helpers near `_insert_page_break`:

```python
def _insert_page_break_before_element(element) -> None:
    p = OxmlElement("w:p")
    r = OxmlElement("w:r")
    br = OxmlElement("w:br")
    br.set(qn("w:type"), "page")
    r.append(br)
    p.append(r)
    element.addprevious(p)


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

Then in `render_amendment_template`, replace this:

```python
        _insert_page_break(doc)

        _apply_nl_signatures(doc, data)
        _apply_en_signatures(doc, data)
```

with this:

```python
        _force_signatures_to_new_page(doc, data)

        _apply_nl_signatures(doc, data)
        _apply_en_signatures(doc, data)
```

Important: remove `_insert_page_break(doc)` there. It adds a page break at the end of the document, not reliably before the signature table.

After this, table explanations become bullets, and the signature table starts at the top of a new page.
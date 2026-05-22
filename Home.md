Replace this **entire current block** inside `_apply_wijzigingen_section`, inside the `if idx < len(new_lines):` section:

```python
            plan_for_line = table_plan_by_line_idx.get(idx)

            if plan_for_line:
                clause_plan_for_line = clause_plan_by_line_idx.get(idx)

            if clause_plan_for_line:
                anchor = target_para

                for paragraph_text in clause_plan_for_line.get("paragraphs", []) or []:
                    if not isinstance(paragraph_text, str) or not paragraph_text.strip():
                        continue

                    p_new = _insert_paragraph_after(anchor, paragraph_text.strip())
                    apply_calibri_style_to_paragraph(p_new)
                    _normalize_paragraph_text(p_new)
                    anchor = p_new

                for bullet_text in clause_plan_for_line.get("bullets", []) or []:
                    if not isinstance(bullet_text, str) or not bullet_text.strip():
                        continue

                    p_new = _insert_paragraph_after(anchor, bullet_text.strip())
                    try:
                        p_new.style = "List Bullet"
                    except Exception:
                        p_new.text = "• " + bullet_text.strip()

                    apply_calibri_style_to_paragraph(p_new)
                    _normalize_paragraph_text(p_new)
                    anchor = p_new
                headers, rows = _rows_for_plan(plan_for_line)

                if headers and rows:
                    inserted_table = _insert_table_after_paragraph(target_para, headers, rows)

                    notes_key = "notes_after_table" if lang == "en" else "notities_na_tabel"
                    notes = plan_for_line.get(notes_key, []) or []

                    note_anchor_element = inserted_table._tbl.getnext()
                    note_anchor = Paragraph(note_anchor_element, target_para._parent) if note_anchor_element is not None else target_para

                    for note in notes:
                        if not isinstance(note, str) or not note.strip():
                            continue
                        p_note = _insert_paragraph_after(note_anchor, note.strip())
                        apply_calibri_style_to_paragraph(p_note)
                        _normalize_paragraph_text(p_note)
                        note_anchor = p_note
```

with the block you pasted:

```python
            plan_for_line = table_plan_by_line_idx.get(idx)

            if plan_for_line:
                headers, rows = _rows_for_plan(plan_for_line)

                if headers and rows:
                    inserted_table = _insert_table_after_paragraph(target_para, headers, rows)

                    notes_key = "notes_after_table" if lang == "en" else "notities_na_tabel"
                    notes = plan_for_line.get(notes_key, []) or []

                    note_anchor_element = inserted_table._tbl.getnext()
                    note_anchor = Paragraph(note_anchor_element, target_para._parent) if note_anchor_element is not None else target_para

                    for note in notes:
                        if not isinstance(note, str) or not note.strip():
                            continue
                        p_note = _insert_paragraph_after(note_anchor, note.strip())
                        apply_calibri_style_to_paragraph(p_note)
                        _normalize_paragraph_text(p_note)
                        note_anchor = p_note

            clause_plan_for_line = clause_plan_by_line_idx.get(idx)

            if clause_plan_for_line:
                anchor = target_para

                for paragraph_text in clause_plan_for_line.get("paragraphs", []) or []:
                    if not isinstance(paragraph_text, str) or not paragraph_text.strip():
                        continue

                    p_new = _insert_paragraph_after(anchor, paragraph_text.strip())
                    apply_calibri_style_to_paragraph(p_new)
                    _normalize_paragraph_text(p_new)
                    anchor = p_new

                for bullet_text in clause_plan_for_line.get("bullets", []) or []:
                    if not isinstance(bullet_text, str) or not bullet_text.strip():
                        continue

                    p_new = _insert_paragraph_after(anchor, bullet_text.strip())
                    try:
                        p_new.style = "List Bullet"
                    except Exception:
                        p_new.text = "• " + bullet_text.strip()

                    apply_calibri_style_to_paragraph(p_new)
                    _normalize_paragraph_text(p_new)
                    anchor = p_new
```

The key difference: table rendering and clause rendering must be **two separate sibling blocks**, not nested inside each other.


In `_insert_table_after_paragraph`, replace this block:

```python
    _apply_full_grid_borders(table)
    _set_table_widths(table)

    hdr_cells = table.rows[0].cells
    for i, header in enumerate(headers):
        hdr_cells[i].text = header

    for row_vals in rows:
        row_cells = table.add_row().cells
        for i, val in enumerate(row_vals):
            row_cells[i].text = val
```

with this:

```python
    _apply_full_grid_borders(table)

    hdr_cells = table.rows[0].cells
    for i, header in enumerate(headers):
        hdr_cells[i].text = header

    for row_vals in rows:
        row_cells = table.add_row().cells
        for i, val in enumerate(row_vals):
            row_cells[i].text = val

    _set_table_widths(table)
```

So `_set_table_widths(table)` goes **after all rows are added**, before this existing block:

```python
    for row in table.rows:
        for cell in row.cells:
            for p in cell.paragraphs:
                _normalize_paragraph_text(p)
```

Final order inside `_insert_table_after_paragraph` should be:

```python
    _apply_full_grid_borders(table)

    # fill header
    ...

    # add rows
    ...

    _set_table_widths(table)

    # normalize/style
    ...
```
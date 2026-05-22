No, it is **not correct yet**. You have the right helpers, but two blocks are indented wrong, so clause patches and table patches will behave incorrectly.

**1. Fix `_build_wijzigingen_section_lines`**

In the English section, replace this bad block:

```python
        for plan in table_plans:
            for plan in _get_clause_patches(data, "en"):
                intro = (plan.get("intro_clause") or "").strip()
                if not intro:
                    ref = (plan.get("target_clause") or "").strip()
                    intro = (
                        f"{ref} of the Agreement will be replaced with the following clause:"
                        if ref else
                        "The Agreement will be replaced with the following clause:"
                    )

                lines.append(f"2.{current_number}. {intro}")
                current_number += 1
            if not _table_patch_has_rows(plan, "en"):
                continue
```

with this:

```python
        for plan in table_plans:
            if not _table_patch_has_rows(plan, "en"):
                continue

            intro = (plan.get("intro_clause") or "").strip()
            if not intro:
                ref = (
                    plan.get("target_clause")
                    or data.get("Description Clause Reference")
                    or data.get("Finance Clause Reference")
                    or ""
                )
                intro = (
                    f"{ref} of the Agreement will be entirely replaced with the following clause:"
                    if ref else
                    "The Agreement will be entirely replaced with the following clause:"
                )

            lines.append(f"2.{current_number}. {intro}")
            current_number += 1

        for plan in _get_clause_patches(data, "en"):
            intro = (plan.get("intro_clause") or "").strip()
            if not intro:
                ref = (plan.get("target_clause") or "").strip()
                intro = (
                    f"{ref} of the Agreement will be replaced with the following clause:"
                    if ref else
                    "The Agreement will be replaced with the following clause:"
                )

            lines.append(f"2.{current_number}. {intro}")
            current_number += 1
```

In the Dutch section, replace this bad block:

```python
    for plan in table_plans:
        for plan in _get_clause_patches(data, "nl"):
            intro = (plan.get("intro_clause") or "").strip()
            if not intro:
                ref = (plan.get("doel_artikel") or "").strip()
                intro = (
                    f"{ref} van de Overeenkomst wordt vervangen door het volgende artikel:"
                    if ref else
                    "De Overeenkomst wordt vervangen door de volgende bepaling:"
                )

            lines.append(f"2.{current_number}. {intro}")
            current_number += 1
        if not _table_patch_has_rows(plan, "nl"):
            continue
```

with this:

```python
    for plan in table_plans:
        if not _table_patch_has_rows(plan, "nl"):
            continue

        intro = (plan.get("intro_clause") or "").strip()
        if not intro:
            ref = (
                plan.get("doel_artikel")
                or data.get("Omschrijving Artikelnummer")
                or data.get("Financieel Artikelnummer")
                or ""
            )
            intro = (
                f"Artikel {ref} van de Overeenkomst wordt in zijn geheel vervangen door het volgende artikel:"
                if ref else
                "De Overeenkomst wordt in zijn geheel vervangen door de volgende bepaling:"
            )

        lines.append(f"2.{current_number}. {intro}")
        current_number += 1

    for plan in _get_clause_patches(data, "nl"):
        intro = (plan.get("intro_clause") or "").strip()
        if not intro:
            ref = (plan.get("doel_artikel") or "").strip()
            intro = (
                f"{ref} van de Overeenkomst wordt vervangen door het volgende artikel:"
                if ref else
                "De Overeenkomst wordt vervangen door de volgende bepaling:"
            )

        lines.append(f"2.{current_number}. {intro}")
        current_number += 1
```

**2. Fix `_apply_wijzigingen_section`**

Your current block is wrong because `clause_plan_for_line` is only created inside `if plan_for_line`, and the table is inserted inside the clause block.

Replace this whole block:

```python
            plan_for_line = table_plan_by_line_idx.get(idx)

            if plan_for_line:
                clause_plan_for_line = clause_plan_by_line_idx.get(idx)

            if clause_plan_for_line:
                anchor = target_para
                ...
                headers, rows = _rows_for_plan(plan_for_line)

                if headers and rows:
                    inserted_table = _insert_table_after_paragraph(target_para, headers, rows)
                    ...
```

with this:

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

**3. Fix table spacing**

In `_insert_table_after_paragraph`, you currently undo your `_style_table` spacing here:

```python
                p.paragraph_format.space_after = Pt(0)
```

Change it to:

```python
                p.paragraph_format.space_after = Pt(2)
                p.paragraph_format.line_spacing = 1
```

Also move this:

```python
    _set_table_widths(table)
```

from immediately after `_apply_full_grid_borders(table)` to **after all rows are added**, like this:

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

After these changes, the renderer logic is structurally correct: table patches render as tables, clause patches render as paragraphs/bullets, and they no longer depend on each other.
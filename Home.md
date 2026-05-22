The log shows the second plan **exists enough to create the line**:

```text
2.3. Clause 6.1 Finances ...
```

But `_apply_wijzigingen_section()` only renders the **first** table plan:

```python
table_plan = table_plans[0] if table_plans else {}
```

So change `_apply_wijzigingen_section()`.

**Replace This Whole Part**

Inside `_apply_wijzigingen_section()`, replace from:

```python
inline_headers, inline_rows = _extract_inline_finance_table(data, lang)
table_plans = _get_table_patches(data, lang)
table_plan = table_plans[0] if table_plans else {}
table_patch_inserted = False
print("[DEBUG renderer parsed table_plan]", table_plan)
print("[DEBUG renderer table_patch_has_rows]", _table_patch_has_rows(table_plan, lang))

if _table_patch_has_rows(table_plan, lang):
    inline_headers = [str(h or "") for h in (table_plan.get("headers") or [])]
    raw_rows = table_plan.get("rows") or []

    inline_rows = []
    for row in raw_rows:
        if isinstance(row, dict):
            inline_rows.append([str(row.get(h, "") or "") for h in inline_headers])
        elif isinstance(row, list):
            inline_rows.append([str(v or "") for v in row])
```

to:

```python
inline_headers, inline_rows = _extract_inline_finance_table(data, lang)
table_plans = _get_table_patches(data, lang)

print("[DEBUG renderer table_plans count]", len(table_plans))
for p_i, p in enumerate(table_plans):
    print(f"[DEBUG renderer table_plan {p_i}]", p)
    print(f"[DEBUG renderer table_plan {p_i} has_rows]", _table_patch_has_rows(p, lang))

def _rows_for_plan(plan: dict) -> tuple[list[str], list[list[str]]]:
    headers = [str(h or "") for h in (plan.get("headers") or [])]
    raw_rows = plan.get("rows") or []

    rows = []
    for row in raw_rows:
        if isinstance(row, dict):
            rows.append([str(row.get(h, "") or "") for h in headers])
        elif isinstance(row, list):
            rows.append([str(v or "") for v in row])

    return headers, rows
```

**Replace The Single-Table Matching Block**

Replace this whole block:

```python
finance_table_inserted = False
finance_clause_idx = None

def _norm_line(value: str) -> str:
    value = _strip_clause_number(value or "")
    value = re.sub(r"\s+", " ", value)
    return value.strip().lower()

if _table_patch_has_rows(table_plan, lang):
    intro_clause = _norm_line(table_plan.get("intro_clause") or "")

    for i, line in enumerate(new_lines):
        if intro_clause and _norm_line(line) == intro_clause:
            finance_clause_idx = i
            break

    # Fallback: if intro text changed slightly, attach table to the table-patch line.
    if finance_clause_idx is None:
        for i, line in enumerate(new_lines):
            low = _norm_line(line)
            if (
                "following clause" in low
                or "volgende bepaling" in low
                or "following fees" in low
                or "de volgende vergoeding" in low
                or "de volgende tarieven" in low
            ):
                finance_clause_idx = i
                break

print("[RENDER DEBUG] finance_clause_idx:", finance_clause_idx)
print("[RENDER DEBUG] inline_headers:", inline_headers)
print("[RENDER DEBUG] inline_rows:", inline_rows)
```

with:

```python
def _norm_line(value: str) -> str:
    value = _strip_clause_number(value or "")
    value = re.sub(r"\s+", " ", value)
    return value.strip().lower()

table_plan_by_line_idx = {}

for plan in table_plans:
    if not _table_patch_has_rows(plan, lang):
        continue

    intro_clause = _norm_line(plan.get("intro_clause") or "")
    if not intro_clause:
        continue

    for i, line in enumerate(new_lines):
        if i in table_plan_by_line_idx:
            continue
        if _norm_line(line) == intro_clause:
            table_plan_by_line_idx[i] = plan
            break

print("[RENDER DEBUG] table_plan_by_line_idx:", table_plan_by_line_idx)
```

**Replace The Insert Condition In The Placeholder Loop**

Find this block:

```python
if (
    inline_headers and inline_rows
    and not finance_table_inserted
    and not table_patch_inserted
    and finance_clause_idx is not None
    and idx == finance_clause_idx
):
    inserted_table = _insert_table_after_paragraph(target_para, inline_headers, inline_rows)
    finance_table_inserted = True
    table_patch_inserted = True

    notes_key = "notes_after_table" if lang == "en" else "notities_na_tabel"
    notes = table_plan.get(notes_key, []) or []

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

Replace with:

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
```

After this, your renderer should insert:

```text
2.2 Clause 2 ...
[Service | Budget table]

2.3 Clause 6.1 ...
[finance/rates table]

2.4 Term extension ...
```

Right now it only inserts the first because `_apply_wijzigingen_section()` is still single-table logic.
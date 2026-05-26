Yes, I agree: **the budget cap note must not appear under Clause 2 / Description**. It belongs only under **Clause 6.1 / Finance**.

Do these exact changes.

**1. Prompt Fix**

In `prompts.py`, inside `TABLE_PATCH_BLOCK`, find this rule:

```text
- Notes after a table must be used only for short non-bullet explanatory text directly tied to that table.
```

Replace it with:

```text
- notes_after_table / notities_na_tabel may only contain notes directly tied to the table's legal subject.
- If the table is under DESCRIPTION / OMSCHRIJVING, do NOT put finance notes there.
- Budget cap, monthly guaranteed budget, invoicing, payment approval, total fees, and "may not be exceeded" wording belong in Clause Patch Plans for the finance/payment clause, not in notes_after_table for a description/services table.
- For a DESCRIPTION table, notes_after_table should normally be [] unless the note explains the service scope itself.
```

Then add this under `CLAUSE PATCH RULES`:

```text
- Finance concepts such as total budget cap, monthly guaranteed budget, invoicing, payment approval, VAT, and exceeding budget must be rendered as bullets under the finance clause, not under a description/service table.
```

**2. Renderer Safety Fix**

In `template_renderer.py`, add these helpers near `_table_patch_has_rows`:

```python
def _is_finance_target(plan: dict, lang: str) -> bool:
    if lang == "en":
        target = " ".join([
            str(plan.get("target_clause") or ""),
            str(plan.get("target_section") or ""),
            str(plan.get("intro_clause") or ""),
        ]).lower()
        return any(w in target for w in ["finance", "finances", "fee", "fees", "budget", "payment", "clause 6"])
    
    target = " ".join([
        str(plan.get("doel_artikel") or ""),
        str(plan.get("doel_sectie") or ""),
        str(plan.get("intro_clause") or ""),
    ]).lower()
    return any(w in target for w in ["financ", "tarief", "vergoeding", "budget", "betaling", "artikel 6"])


def _is_finance_note(text: str) -> bool:
    low = (text or "").lower()
    return any(w in low for w in [
        "total budget",
        "budget is capped",
        "capped at",
        "may not be exceeded",
        "monthly guaranteed budget",
        "flexible budget is invoiced",
        "written approval",
        "excluding vat",
        "totaal budget",
        "budget is gemaximeerd",
        "mag niet worden overschreden",
        "exclusief btw",
        "schriftelijke goedkeuring",
    ])
```

Now in `_apply_wijzigingen_section`, find this block inside the table note loop:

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

Replace it with:

```python
                    for note in notes:
                        if not isinstance(note, str) or not note.strip():
                            continue

                        # Do not render finance/budget notes under non-finance tables.
                        # Example: Clause 2 DESCRIPTION table must not get the EUR 15.000 budget cap note.
                        if _is_finance_note(note) and not _is_finance_target(plan_for_line, lang):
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

**3. Expected Data Shape**

For the Clause 2 table patch, the model should output:

```json
"notes_after_table": []
```

For Clause 6.1, the cap should be in `Clause Patch Plans` bullets:

```json
{
  "target_clause": "Clause 6.1",
  "intro_clause": "Clause 6.1 of the Work Order will be replaced with the following clause:",
  "paragraphs": [
    "In accordance with the Schedule Finances to the FA, NN shall pay Supplier the following fees:"
  ],
  "bullets": [
    "The Frank!Development monthly guaranteed budget is due at the start of this agreement for a total of EUR 9.786,- excluding VAT.",
    "The Frank!Development flexible budget is invoiced monthly after written approval by the (Delegated) Asset Owner or budget holder to Ibis4SAPPM and/or Ibis4GBA.",
    "The total budget of this Work Order is capped at EUR 15.000,- excluding VAT and may not be exceeded without prior written approval."
  ]
}
```

That gives you the rule you want: **no EUR 15.000 cap note after Clause 2; only in Finance.**
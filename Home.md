The error happens because you removed `"stage"` from `_ensure_state()`.

Change this:

```python
def _ensure_state():
    defaults = {
        "file_names": {"pdf": None, "msg": None, "previous": None},
        "show_summaries": False,
        "show_requested_changes": False,
    }
```

to this:

```python
def _ensure_state():
    defaults = {
        "stage": "upload",
        "entities": None,
        "edited": None,
        "bundle": None,
        "case_id": None,
        "lang": "nl",
        "generated_pdf": None,
        "generated_docx": None,
        "file_names": {"pdf": None, "msg": None, "previous": None},
        "show_summaries": False,
        "show_requested_changes": False,
    }
```

Also fix this condition:

```python
if confirm.startswith("✏️"):
```

to this, because you removed the emoji from the radio option:

```python
if confirm.startswith("No"):
```

Optional but consistent: change this button too:

```python
if colB.button("↩️ Start over"):
```

to:

```python
if colB.button("Start over"):
```
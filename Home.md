Your `_ensure_state()` creates `defaults`, but it never applies them to `st.session_state`.

Change this:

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

    for k, v in defaults.items():
        if k not in st.session_state:
            st.session_state[k] = v
```

That missing `for` loop is the reason `stage` is still not initialized.
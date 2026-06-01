Not fully. You still have a duplicate page-break problem.

You changed this in `_insert_annexes_from_data()`:

```python
if annex_number > 1:
    _insert_page_break(doc)
```

but `_insert_annex_block()` already has:

```python
if annex_number > 1:
    _insert_page_break(document)
```

So for annex 2 and later, you now insert **two page breaks**.

### Change 1

In the EN path, change this:

```python
if annex_number > 1:
    _insert_page_break(doc)

_insert_annex_block(doc, annex_number, title, clean_body.strip())
annex_number += 1
```

to this:

```python
_insert_annex_block(doc, annex_number, title, clean_body.strip())
annex_number += 1
```

### Change 2

In the NL path, change this:

```python
if annex_number > 1:
    _insert_page_break(doc)

clean_body = _clean_annex_body(value)

_insert_annex_block(
    doc,
    annex_number,
    f'BIJLAGE "{title_base}" (GEWIJZIGD)',
    clean_body.strip(),
)
```

to this:

```python
clean_body = _clean_annex_body(value)

_insert_annex_block(
    doc,
    annex_number,
    f'BIJLAGE "{title_base}" (GEWIJZIGD)',
    clean_body.strip(),
)
```

### Why

Only one function should control page breaks.

Keep this one inside `_insert_annex_block()`:

```python
if annex_number > 1:
    _insert_page_break(document)
```

Remove the page-break logic from `_insert_annexes_from_data()` completely.
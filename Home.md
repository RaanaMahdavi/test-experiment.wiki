Yes. The more efficient fix is **do not add the extra page break unless you actually insert an annex** and avoid deleting all page breaks globally.

Your blank page is likely from this line in `_insert_annexes_from_data()`:

```python
if annex_number == 1:
    _insert_page_break(doc)
```

That always adds a page break before the first annex. If your template already has a break before signatures, this can create an empty page.

### Best efficient change

Change this in the EN path:

```python
if annex_number == 1:
    _insert_page_break(doc)

_insert_annex_block(doc, annex_number, title, clean_body.strip())
```

to this:

```python
if annex_number > 1:
    _insert_page_break(doc)

_insert_annex_block(doc, annex_number, title, clean_body.strip())
```

And in the NL path, change this:

```python
if annex_number == 1:
    _insert_page_break(doc)

clean_body = _clean_annex_body(value)

_insert_annex_block(
```

to this:

```python
if annex_number > 1:
    _insert_page_break(doc)

clean_body = _clean_annex_body(value)

_insert_annex_block(
```

### Why

Your `_insert_annex_block()` already does this:

```python
if annex_number > 1:
    _insert_page_break(document)
```

So the page break before the first annex is extra. Removing it is cleaner than adding a cleanup function.

### Important

Because `_insert_annex_block()` already inserts page breaks between annexes, you can also remove the outer page-break logic entirely.

Even cleaner:

In `_insert_annexes_from_data()`, delete both blocks:

```python
if annex_number == 1:
    _insert_page_break(doc)
```

Then let `_insert_annex_block()` handle only annex 2, 3, etc.
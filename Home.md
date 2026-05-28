`Edit selected fields` is hidden because your condition is wrong.

Your radio values are:

```python
["Yes – everything is correct", " No – review and edit"]
```

but your condition checks:

```python
if confirm.startswith("✏️"):
```

That will never be true.

Change this:

```python
if confirm.startswith("✏️"):
    st.subheader("2️⃣ Edit selected fields")
```

to this:

```python
if confirm.strip().startswith("No"):
    st.subheader("Edit selected fields")
```

Also change this radio line to remove the accidental leading space:

```python
["Yes – everything is correct", " No – review and edit"],
```

to:

```python
["Yes – everything is correct", "No – review and edit"],
```

Then the `Edit selected fields` section will show when you select `No – review and edit`.
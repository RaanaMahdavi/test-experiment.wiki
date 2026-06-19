It stopped during the chunk:

```text
Predicting rows 47001-47500
```

The last fully saved chunk is:

```text
46501-47000
```

So you do **not** need to start from the beginning. About **47,000 rows are already saved**.

Now run a **resume version** that skips already processed `record_key`s.

Add this function to your notebook:

```python
def load_already_processed_keys() -> set:
    if not path_exists(OUT_PATH):
        return set()

    try:
        processed_pdf = (
            spark.read.parquet(OUT_PATH)
            .select("record_key")
            .dropna()
            .dropDuplicates()
            .toPandas()
        )
        keys = set(processed_pdf["record_key"].astype(str))
        print("Already processed rows:", len(keys))
        return keys
    except Exception as e:
        print("Could not read processed output, starting from zero:", str(e)[:500])
        return set()
```

Then replace this part in `main()`:

```python
print("Loading and enriching spend to classify...")
new_pdf = load_and_prepare_new_spend()
print("Rows to classify:", len(new_pdf))
```

with this:

```python
print("Loading and enriching spend to classify...")
new_pdf = load_and_prepare_new_spend()
print("Rows before resume filter:", len(new_pdf))

processed_keys = load_already_processed_keys()
if processed_keys:
    new_pdf["record_key"] = new_pdf["record_key"].astype(str)
    new_pdf = new_pdf[~new_pdf["record_key"].isin(processed_keys)].copy()

print("Rows left to classify:", len(new_pdf))
```

Then replace this:

```python
write_mode = "overwrite"
```

with this:

```python
write_mode = "append" if path_exists(OUT_PATH) else "overwrite"
```

Now run:

```python
MAX_ROWS = None
USE_LLM_FOR_UNCERTAIN = True
main(train=False, infer=True)
```

It should say something like:

```text
Already processed rows: 47000
Rows left to classify: 13578
Predicting rows 1-500
```

That is okay: after filtering, the remaining rows are renumbered in pandas chunks, but it will append only the missing rows.

Important: do **not** use `overwrite` now, or it will delete the 47k already completed rows.
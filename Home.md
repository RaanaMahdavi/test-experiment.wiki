Yes, you can fix it more efficiently without making the prompt much longer.

Best fix: **post-process the recital delivery description in code**, because this is deterministic template hygiene. Use the prompt only as a light hint.

**Change 1: Small Prompt Hint**

In `prompts.py`, add only this to `GENERAL_RULES_BLOCK` or `TASK_BLOCK`:

```text
- "Delivery Description" / "Omschrijving Levering" must be a short recital phrase from the title/subtitle, not a full clause. Never use text starting with "Supplier shall deliver/provide".
```

That is enough.

**Change 2: Strong Renderer Fix**

In `template_renderer.py`, replace `_derive_recital_delivery_summary` with this compact version:

```python
def _derive_recital_delivery_summary(raw: str, lang: str) -> str:
    text = re.sub(r"\s+", " ", (raw or "")).strip(" ,.;:")
    if not text:
        return "services" if lang == "en" else "diensten"

    # Prefer title-page patterns: "for providing X" / "voor levering van X"
    marker = r"\bfor\s+" if lang == "en" else r"\bvoor\s+"
    parts = re.split(marker, text, maxsplit=1, flags=re.IGNORECASE)
    if len(parts) == 2 and len(parts[1]) <= 140:
        return parts[1].strip(" ,.;:")

    # Reject long obligation clauses in recitals.
    bad = (
        "supplier shall deliver",
        "supplier shall provide",
        "leverancier zal",
        "leverancier dient",
        "in accordance with",
    )
    if text.lower().startswith(bad) or "as described under clause" in text.lower():
        return "services" if lang == "en" else "diensten"

    return text[:140].strip(" ,.;:")
```

This is better than expanding prompts because:
- it is deterministic;
- it catches model mistakes every time;
- it keeps the LLM prompt smaller;
- it protects both English and Dutch templates.

One more practical improvement: in your extractor, if you already have the title page text, populate a short field like `Delivery Description Short`. But if you want the minimal fix, the renderer function above is enough.
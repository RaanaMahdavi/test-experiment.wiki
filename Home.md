The issue is now clear enough:

```text
MSG text = 178564 chars
email Table Patch Plan = {}
```

So the email pass is too large/noisy. The LLM is seeing a huge `.msg` dump and only extracting the simple extension sentence. It misses the budget/table part.

`merge.py` is OK. `generator.py` is OK now. Renderer is OK. Fix `extractor.py` by sending a smaller relevant email text to the email LLM pass.

**1. `extractor.py` add helper inside `extract_entities()`**

Put this before `with ThreadPoolExecutor(...)`:

```python
        def _compact_email_for_llm(email_text: str, contract_number: str = "") -> str:
            text = email_text or ""
            if len(text) <= 30000:
                return text

            keywords = [
                contract_number,
                "Frank!Development",
                "Ibis4SAPPM",
                "Ibis4GBA",
                "strippenkaart",
                "budget",
                "tarief",
                "rate",
                "fee",
                "fixed",
                "maximum",
                "15.000",
                "815,50",
                "Looptijd",
                "Investering",
                "Rapportage",
                "Aanvaarding",
                "verleng",
                "extension",
            ]

            chunks = []
            lower = text.lower()

            for kw in keywords:
                if not kw:
                    continue
                pos = lower.find(str(kw).lower())
                if pos == -1:
                    continue
                start = max(0, pos - 3500)
                end = min(len(text), pos + 6000)
                chunk = text[start:end].strip()
                if chunk and chunk not in chunks:
                    chunks.append(chunk)

            head = text[:8000].strip()
            tail = text[-8000:].strip()

            out = [
                "===== EMAIL HEAD =====",
                head,
                "===== RELEVANT EMAIL CHUNKS =====",
                "\n\n--- CHUNK ---\n\n".join(chunks),
                "===== EMAIL TAIL =====",
                tail,
            ]

            return "\n\n".join(p for p in out if p).strip()
```

**2. `extractor.py` use compact email for email pass**

Find:

```python
        email_prompt = build_email_prompt(output_lang, email_lang)
```

Directly after it add:

```python
        contract_number_for_email = (
            re.search(r"\bC\d{8,}\b", contract_text or "") or
            re.search(r"\bC\d{8,}\b", email_text or "")
        )
        contract_number_for_email = contract_number_for_email.group(0) if contract_number_for_email else ""

        email_text_for_llm = _compact_email_for_llm(email_text, contract_number_for_email)

        print("[DEBUG email original len]", len(email_text or ""))
        print("[DEBUG email compact len]", len(email_text_for_llm or ""))
        print("[DEBUG compact contains Frank]", "Frank!Development" in email_text_for_llm)
        print("[DEBUG compact contains 15.000]", "15.000" in email_text_for_llm)
        print("[DEBUG compact contains 815]", "815,50" in email_text_for_llm)
```

Then replace this in the email future:

```python
                email_text,
```

with:

```python
                email_text_for_llm,
```

So this:

```python
            fut_email = ex.submit(
                self._call_llm_json,
                email_prompt,
                email_text,
                output_lang,
                False,
                "EMAIL PASS",
            )
```

becomes:

```python
            fut_email = ex.submit(
                self._call_llm_json,
                email_prompt,
                email_text_for_llm,
                output_lang,
                False,
                "EMAIL PASS",
            )
```

**3. `prompts.py` move table patch earlier**

In `build_email_prompt()`, change this order:

```python
        + schedule_block
        + build_email_annex_blocks(output_lang)
        + change_plan_block
        + TABLE_PATCH_BLOCK
```

to this:

```python
        + TABLE_PATCH_BLOCK
        + schedule_block
        + build_email_annex_blocks(output_lang)
        + change_plan_block
```

This makes the table instruction harder to miss.

**4. `prompts.py` add fields to allowed email text**

In `EMAIL_ANNEX_BLOCK_EN`, under allowed fields, add:

```text
- "Table Patch Plan"
- "Finance Clause Reference"
- "Description Clause Reference"
```

In `EMAIL_ANNEX_BLOCK_NL`, add:

```text
- "Tabel Wijzigingsplan"
- "Financieel Artikelnummer"
- "Omschrijving Artikelnummer"
```

After this, rerun. You want:

```text
[DEBUG compact contains Frank] True
[DEBUG compact contains 15.000] True
[DEBUG compact contains 815] True
[DEBUG email Table Patch Plan] {'has_table_change': 'yes', ...}
```

If those first three are `True` but `Table Patch Plan` is still `{}`, then we add a small deterministic fallback. But first fix the oversized email context.
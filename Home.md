That error means `_compact_email_for_llm` was added **after** the line where you call it, or it was indented inside another block/function.

In `extractor.py`, inside `extract_entities()`, put the helper **before** this line:

```python
email_text_for_llm = _compact_email_for_llm(email_text, contract_number_for_email)
```

Best place: directly after `_overlay_nonempty()` ends, before `# prompts`.

It should look like this:

```python
        def _overlay_nonempty(base: dict, overlay: dict) -> dict:
            out = dict(base or {})
            for k, v in (overlay or {}).items():
                if isinstance(v, str) and v.strip():
                    out[k] = v
                elif isinstance(v, list) and v:
                    out[k] = v
                elif isinstance(v, dict) and v:
                    out[k] = v
            return out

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

        # prompts
        amend_prompt = build_amendment_prompt(output_lang)
        contract_prompt = build_contract_prompt(output_lang)
        email_prompt = build_email_prompt(output_lang, email_lang)
```

Key point: same indentation as `_overlay_nonempty`, and above the call.
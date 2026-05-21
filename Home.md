Now the issue is **not prompt / merge / renderer**.

Your log proves the important budget numbers are **not present in `email_text` as text**:

```text
[DEBUG email contains 15000] False
[DEBUG email contains 815] False
[DEBUG compact contains 15.000] False
[DEBUG compact contains 815] False
```

So the LLM cannot extract a table because it never receives:

```text
EUR 15.000
EUR 815,50
```

Next check what the extractor actually sees around `Frank!Development`.

**In `extractor.py`**, after these lines:

```python
print("[DEBUG compact contains 815]", "815,50" in email_text_for_llm)
```

add this:

```python
def _debug_snippet(label: str, text: str, needle: str) -> None:
    low = (text or "").lower()
    pos = low.find(needle.lower())
    print(f"[DEBUG {label} pos {needle}]", pos)
    if pos >= 0:
        start = max(0, pos - 1200)
        end = min(len(text), pos + 2500)
        print(f"[DEBUG {label} snippet {needle}]")
        print(text[start:end])

_debug_snippet("email", email_text, "Frank!Development")
_debug_snippet("email", email_text, "Investering")
_debug_snippet("email", email_text, "budget")
_debug_snippet("email", email_text, "Looptijd")
_debug_snippet("email", email_text, "815")
_debug_snippet("email", email_text, "15")
```

Run once and look at the snippets.

What we need to know:

1. Are the numbers missing completely?
2. Are they extracted differently, like:
   - `15 000`
   - `15. 000`
   - `15,000`
   - `815, 50`
   - `€\n815,50`
3. Are they only in an attached `.doc` that your code currently skips?

Your `file_reader.py` currently has this:

```python
if name_lower.endswith(".doc"):
    label = name or f"attachment-{i}.doc"
    handle_message(f"ATTACHMENT DOC not supported (skip): {label}", "yellow")
    continue
```

So if the “ingevulde template” is a `.doc`, you are skipping the attachment that probably contains the expected table.

Check your logs for:

```text
ATTACHMENT DOC not supported (skip)
```

If yes, that is the real cause.

So do this first: add the snippets, rerun, and check whether the values are absent or just formatted differently.
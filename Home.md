The issue is now clear: your `.msg` is being read as **raw MIME text**, not as parsed Outlook attachments.

This proves it:

```text
Content-Type: application/vnd.openxmlformats-officedocument.wordprocessingml.document
filename="...Frank!Development 2026_CONCEPT.docx"
Content-Transfer-Encoding: base64
```

So the table values are inside the attached `.docx`, but your current extractor is not decoding that base64 attachment. Fix `file_reader.py`.

**1. Add imports in `file_reader.py`**

At the top:

```python
from email import policy
from email.parser import BytesParser
```

**2. Add this helper in `file_reader.py`, before `_extract_msg`**

```python
def _extract_mime_email(path: Path) -> str:
    parts = []

    try:
        raw = path.read_bytes()
        msg = BytesParser(policy=policy.default).parsebytes(raw)
    except Exception:
        return ""

    subject = msg.get("subject", "") or ""
    if subject:
        parts.append(f"Subject: {subject}")

    attachment_names = []

    for part in msg.walk():
        if part.is_multipart():
            continue

        content_type = (part.get_content_type() or "").lower()
        filename = part.get_filename() or ""
        filename_lower = filename.lower()

        try:
            payload = part.get_payload(decode=True)
        except Exception:
            payload = None

        if filename:
            attachment_names.append(filename)

        if content_type == "text/plain" and payload:
            charset = part.get_content_charset() or "utf-8"
            text = payload.decode(charset, errors="replace")
            if text.strip():
                parts.append("===== MIME PLAIN TEXT START =====")
                parts.append(text.strip())
                parts.append("===== MIME PLAIN TEXT END =====")

        elif content_type == "text/html" and payload:
            charset = part.get_content_charset() or "utf-8"
            html = payload.decode(charset, errors="replace")
            soup = BeautifulSoup(html, "html.parser")
            text = soup.get_text(separator="\n", strip=True)
            if text.strip():
                parts.append("===== MIME HTML TEXT START =====")
                parts.append(text.strip())
                parts.append("===== MIME HTML TEXT END =====")

        elif filename_lower.endswith(".docx") and payload:
            att_text = _extract_docx_bytes_with_numbering(payload)
            if att_text.strip():
                parts.append(f"===== ATTACHMENT TEXT START: {filename} =====")
                parts.append(att_text.strip())
                parts.append(f"===== ATTACHMENT TEXT END: {filename} =====")

        elif filename_lower.endswith(".pdf") and payload:
            att_text = _extract_pdf_bytes(payload)
            if att_text.strip():
                parts.append(f"===== ATTACHMENT TEXT START: {filename} =====")
                parts.append(att_text.strip())
                parts.append(f"===== ATTACHMENT TEXT END: {filename} =====")

    parts.append(f"Attachments: {', '.join(attachment_names) if attachment_names else 'None'}")
    return "\n\n".join(p for p in parts if p and p.strip()).strip()
```

**3. Change `.msg` handling in `extract_text_from_file`**

Replace this:

```python
elif suffix == ".msg":
    try:
        text = _extract_msg(path)
    except Exception:
        text = path.read_text(errors="ignore")
```

with this:

```python
elif suffix == ".msg":
    try:
        text = _extract_msg(path)
    except Exception:
        text = ""

    if (
        not text.strip()
        or "Content-Transfer-Encoding: base64" in text
        or "application/vnd.openxmlformats-officedocument.wordprocessingml.document" in text
    ):
        mime_text = _extract_mime_email(path)
        if mime_text.strip():
            text = mime_text

    if not text.strip():
        text = path.read_text(errors="ignore")
```

After this, rerun. You should see extracted text containing:

```text
15.000
815,50
Investering
Looptijd
```

Then the existing prompt/table patch logic has a chance to work.
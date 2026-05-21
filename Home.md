annex index
from __future__ import annotations
from dataclasses import dataclass
from typing import Dict, List, Tuple
import re
from .pdf_structured_extractor import PDFStructuredExtraction, ExtractedTable

_CURRENCY_RE = re.compile(r'^\s*€\s*[\d\.,]+(?:\s*[-–])?\s*$')

def _split_currency_multiline_cell(cell: str) -> list[str]:
    if cell is None:
        return [""]
    if not isinstance(cell, str):
        return [str(cell)]

    parts = [p.strip() for p in cell.splitlines() if p.strip()]

    # split only if it's exactly 2 currency-like lines
    if len(parts) == 2 and all(_CURRENCY_RE.match(p) for p in parts):
        return parts

    # otherwise keep as single cell (flatten newlines)
    return [cell.replace("\n", " ").strip()]

def normalize_pdf_table_rows(rows: List[List[str]]) -> List[List[str]]:
    """
    Normalize pdf table rows before markdown:
    - flatten newlines in cells
    - for the specific pattern '€ ...\\n€ ...' split into 2 separate cells
    """
    out: List[List[str]] = []
    for r in rows or []:
        new_r: List[str] = []
        for c in r or []:
            new_r.extend(_split_currency_multiline_cell(c))
        if any(x.strip() for x in new_r):
            out.append(new_r)

    # make rectangular
    max_cols = max((len(r) for r in out), default=0)
    out = [r + [""] * (max_cols - len(r)) for r in out]
    return out

@dataclass
class AnnexSlice:
    key: str
    page_start: int
    page_end: int
    text: str
    tables: List[ExtractedTable]

    def text_with_tables_markdown(self) -> str:
        """
        Return annex text + tables rendered as markdown.
        Tables are appended (safe, robust). If you later want to inject them
        near the correct location, we can do bbox-based placement.
        """
        if not self.tables:
            return self.text.strip()

        md_parts: List[str] = [self.text.strip(), "\n\n===== TABLES EXTRACTED FROM PDF =====\n"]
        for ti, t in enumerate(self.tables):
            md_parts.append(f"\n--- TABLE {ti+1} (page {t.page + 1}) ---\n")
            if self.key == "financieel" and ti == 0:
                print("[PDF TABLE RAW financieel #0]", repr(t.rows)[:2000])
            md_parts.append(_table_rows_to_markdown(t.rows))
        return "\n".join(md_parts).strip()


def _table_rows_to_markdown(rows: List[List[str]]) -> str:
    """
    Convert pdfplumber table rows -> markdown.
    Uses first non-empty row as header when possible.
    """

    clean = normalize_pdf_table_rows(rows)
    if not clean:
        return ""

    # normalize column counts
    max_cols = max(len(r) for r in clean)
    clean = [r + [""] * (max_cols - len(r)) for r in clean]

    header = clean[0]
    sep = ["---"] * max_cols
    body = clean[1:] if len(clean) > 1 else []

    out = []
    out.append("| " + " | ".join(header) + " |")
    out.append("| " + " | ".join(sep) + " |")
    for r in body:
        out.append("| " + " | ".join(r) + " |")
    return "\n".join(out)

def build_annex_index(ex: PDFStructuredExtraction, lang: str) -> Dict[str, AnnexSlice]:
    pages = ex.text_by_page
    if lang == "nl":
        heading_re = re.compile(r"^\s*(BIJLAGE\b.*|BIJLAGEN\b.*|ANNEX\b.*)\s*$", re.IGNORECASE)
        key_rules = [
            ("financieel", re.compile(r"\bFINANCI", re.IGNORECASE)),
            ("governance_communicatie", re.compile(r"\bGOVERNANCE\b|\bCOMMUNICAT", re.IGNORECASE)),
            ("implementatiediensten", re.compile(r"\bIMPLEMENTATIEDIENST", re.IGNORECASE)),
            ("saas", re.compile(r"\bSOFTWARE\s+AS\s+A\s+SERVICE\b", re.IGNORECASE)),
        ]
    else:
        heading_re = re.compile(r"^\s*(SCHEDULE\b.*|ANNEX\s*\d+)\s*$", re.IGNORECASE)
        key_rules = [
            ("finance", re.compile(r"\bFINANCE\b|\bFEES\b|\bRATES\b", re.IGNORECASE)),
            ("resource_overview", re.compile(r"\bRESOURCE\s+OVERVIEW\b", re.IGNORECASE)),
            ("governance_communication", re.compile(r"\bGOVERNANCE\b|\bCOMMUNICAT", re.IGNORECASE)),
        ]

    heading_pages: List[Tuple[int, str]] = []
    for i, page_text in enumerate(pages):
        for line in (page_text or "").splitlines():
            if heading_re.match(line.strip()):
                heading_pages.append((i, line.strip()))
                break

    if not heading_pages:
        return {}

    slices: Dict[str, AnnexSlice] = {}
    for idx, (p_start, title) in enumerate(heading_pages):
        p_end = (heading_pages[idx + 1][0] - 1) if idx + 1 < len(heading_pages) else (len(pages) - 1)
        slice_text = "\n".join(pages[p_start:p_end + 1])

        key = None
        for k, rx in key_rules:
            if rx.search(title) or rx.search(slice_text[:2000]):
                key = k
                break
        if key is None:
            continue

        slice_tables = [t for t in ex.tables if p_start <= t.page <= p_end]

        slices[key] = AnnexSlice(
            key=key,
            page_start=p_start,
            page_end=p_end,
            text=slice_text.strip(),
            tables=slice_tables,
        )

    return slices



annex catalog
import os
import re
from typing import Any, Dict, List
import pdfplumber

def extract_lines(pdf_path: str) -> List[Dict[str, Any]]:
    """
    Extract all lines from the PDF, keeping page + line numbers.
    """
    if not os.path.exists(pdf_path):
        raise FileNotFoundError(f"PDF not found: {pdf_path}")

    with pdfplumber.open(pdf_path) as pdf:
        all_lines: List[Dict[str, Any]] = []
        for pi, page in enumerate(pdf.pages):
            text = page.extract_text() or ""
            for li, line in enumerate(text.splitlines()):
                norm = line.replace("\u00a0", " ").strip()
                all_lines.append(
                    {
                        "page": pi + 1,     # 1-based page index
                        "line_no": li + 1,  # 1-based line index within page
                        "text": norm,
                    }
                )
    return all_lines


def detect_annex_starts(all_lines: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
    """
    Detect annex title lines.

    Patterns handled (case-insensitive, various quotes):
    - BIJLAGE "DELIVERABLES"
    - BIJLAGE “FINANCIËN”
    - BIJLAGE 'GOVERNANCE EN COMMUNICATIE'
    - Annex "Definitions"
    - ANNEX "Some title"
    """
    title_pattern = re.compile(
        r'^\s*'
        r'(?P<keyword>BIJLAGE|Bijlage|ANNEX|Annex)\s*'
        r'[\"\'“‘]?(?P<title>.+?)[\"\'”’]?\s*$',
        re.IGNORECASE,
    )

    starts: List[Dict[str, Any]] = []
    for idx, row in enumerate(all_lines):
        m = title_pattern.match(row["text"])
        if m:
            keyword = m.group("keyword")
            title = m.group("title").strip()
            starts.append(
                {
                    "idx": idx,               # global index in all_lines
                    "page": row["page"],
                    "line_no": row["line_no"],
                    "keyword": keyword,
                    "title": title,
                    "raw": row["text"],
                }
            )
    return starts


def build_annex_catalog(pdf_path: str, debug: bool = False) -> List[Dict[str, Any]]:
    """
    Build annex catalog = list of dicts:
      {
        "id": "a0",                # stable ID for LLM routing
        "title": "FINANCIËN",
        "raw_title": 'BIJLAGE “FINANCIËN”',
        "keyword": "BIJLAGE",
        "start_page": 7,
        "end_page": 8,
        "text": "<full annex text>"
      }
    """
    all_lines = extract_lines(pdf_path)
    pages = max((l["page"] for l in all_lines), default=0)

    # if debug:
    #     print("\n==============================")
    #     print("PDF READ OK")
    #     print("Path :", pdf_path)
    #     print("Pages:", pages)
    #     print("==============================\n")
    #     print(f"TOTAL LINES EXTRACTED: {len(all_lines)}\n")
    #     print("===== FIRST 50 LINES (RAW) =====")
    #     for row in all_lines[:50]:
    #         print(f"[P{row['page']:02d}] {row['text']}")
    #     print("================================\n")

    starts = detect_annex_starts(all_lines)
    if not starts:
        if debug:
            print("[WARN] No annex titles detected.")
        return []

    catalog: List[Dict[str, Any]] = []
    for i, s in enumerate(starts):
        start_idx = s["idx"]
        end_idx = starts[i + 1]["idx"] - 1 if i + 1 < len(starts) else len(all_lines) - 1

        chunk = all_lines[start_idx : end_idx + 1]
        text = "\n".join(c["text"] for c in chunk)

        catalog.append(
            {
                "id": f"a{i}",              # stable ID for the list position
                "title": s["title"],        # DELIVERABLES, FINANCIËN
                "raw_title": s["raw"],      # full line as in PDF
                "keyword": s["keyword"],    # BIJLAGE / ANNEX
                "start_page": chunk[0]["page"],
                "end_page": chunk[-1]["page"],
                "text": text,
            }
        )


    return catalog
tract cashe
import os
import re
from typing import Any, Dict, List
import pdfplumber

def extract_lines(pdf_path: str) -> List[Dict[str, Any]]:
    """
    Extract all lines from the PDF, keeping page + line numbers.
    """
    if not os.path.exists(pdf_path):
        raise FileNotFoundError(f"PDF not found: {pdf_path}")

    with pdfplumber.open(pdf_path) as pdf:
        all_lines: List[Dict[str, Any]] = []
        for pi, page in enumerate(pdf.pages):
            text = page.extract_text() or ""
            for li, line in enumerate(text.splitlines()):
                norm = line.replace("\u00a0", " ").strip()
                all_lines.append(
                    {
                        "page": pi + 1,     # 1-based page index
                        "line_no": li + 1,  # 1-based line index within page
                        "text": norm,
                    }
                )
    return all_lines


def detect_annex_starts(all_lines: List[Dict[str, Any]]) -> List[Dict[str, Any]]:
    """
    Detect annex title lines.

    Patterns handled (case-insensitive, various quotes):
    - BIJLAGE "DELIVERABLES"
    - BIJLAGE “FINANCIËN”
    - BIJLAGE 'GOVERNANCE EN COMMUNICATIE'
    - Annex "Definitions"
    - ANNEX "Some title"
    """
    title_pattern = re.compile(
        r'^\s*'
        r'(?P<keyword>BIJLAGE|Bijlage|ANNEX|Annex)\s*'
        r'[\"\'“‘]?(?P<title>.+?)[\"\'”’]?\s*$',
        re.IGNORECASE,
    )

    starts: List[Dict[str, Any]] = []
    for idx, row in enumerate(all_lines):
        m = title_pattern.match(row["text"])
        if m:
            keyword = m.group("keyword")
            title = m.group("title").strip()
            starts.append(
                {
                    "idx": idx,               # global index in all_lines
                    "page": row["page"],
                    "line_no": row["line_no"],
                    "keyword": keyword,
                    "title": title,
                    "raw": row["text"],
                }
            )
    return starts


def build_annex_catalog(pdf_path: str, debug: bool = False) -> List[Dict[str, Any]]:
    """
    Build annex catalog = list of dicts:
      {
        "id": "a0",                # stable ID for LLM routing
        "title": "FINANCIËN",
        "raw_title": 'BIJLAGE “FINANCIËN”',
        "keyword": "BIJLAGE",
        "start_page": 7,
        "end_page": 8,
        "text": "<full annex text>"
      }
    """
    all_lines = extract_lines(pdf_path)
    pages = max((l["page"] for l in all_lines), default=0)

    # if debug:
    #     print("\n==============================")
    #     print("PDF READ OK")
    #     print("Path :", pdf_path)
    #     print("Pages:", pages)
    #     print("==============================\n")
    #     print(f"TOTAL LINES EXTRACTED: {len(all_lines)}\n")
    #     print("===== FIRST 50 LINES (RAW) =====")
    #     for row in all_lines[:50]:
    #         print(f"[P{row['page']:02d}] {row['text']}")
    #     print("================================\n")

    starts = detect_annex_starts(all_lines)
    if not starts:
        if debug:
            print("[WARN] No annex titles detected.")
        return []

    catalog: List[Dict[str, Any]] = []
    for i, s in enumerate(starts):
        start_idx = s["idx"]
        end_idx = starts[i + 1]["idx"] - 1 if i + 1 < len(starts) else len(all_lines) - 1

        chunk = all_lines[start_idx : end_idx + 1]
        text = "\n".join(c["text"] for c in chunk)

        catalog.append(
            {
                "id": f"a{i}",              # stable ID for the list position
                "title": s["title"],        # DELIVERABLES, FINANCIËN
                "raw_title": s["raw"],      # full line as in PDF
                "keyword": s["keyword"],    # BIJLAGE / ANNEX
                "start_page": chunk[0]["page"],
                "end_page": chunk[-1]["page"],
                "text": text,
            }
        )


    return catalog
pdf structured extractor
from __future__ import annotations
from dataclasses import dataclass
from pathlib import Path
from typing import List, Dict, Any, Tuple
import hashlib
import pdfplumber
from .table_utils import extract_tables_from_page, raw_tables_from_page

@dataclass
class ExtractedTable:
    page: int  # 0-based page index
    bbox: Tuple[float, float, float, float]  # (x0, top, x1, bottom)
    rows: List[List[str]]  # raw cell strings

@dataclass
class PDFStructuredExtraction:
    text_by_page: List[str]
    tables: List[ExtractedTable]
    meta: Dict[str, Any]

def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(1024 * 1024), b""):
            h.update(chunk)
    return h.hexdigest()

def extract_pdf_text_and_tables(pdf_path: Path, debug: bool = False) -> PDFStructuredExtraction:
    """
    Structured extraction used by annex_index:
    - text_by_page: list[str]
    - tables: list[ExtractedTable] (page, bbox, rows)
    - meta: includes tables_md_by_page for debugging / later rendering
    """
    text_by_page: List[str] = []
    tables: List[ExtractedTable] = []

    # For debugging and optional rendering later:
    tables_md_by_page: List[List[str]] = []

    with pdfplumber.open(str(pdf_path)) as pdf:
        total_pages = len(pdf.pages)

        if debug:
            print("\n==============================")
            print("[ANNEX DEBUG] PDF STRUCTURED EXTRACTION")
            print("Path :", str(pdf_path))
            print("Pages:", total_pages)
            print("==============================\n")

        for i, page in enumerate(pdf.pages):
            page_number = i + 1

            # Extract text
            text = page.extract_text() or ""
            text_by_page.append(text)

            # Extract tables (Markdown preview)
            md_tables = extract_tables_from_page(page)
            tables_md_by_page.append(md_tables)

            # Extract raw tables for annex_index logic
            raw = raw_tables_from_page(page)
            for bbox, rows in raw:
                tables.append(
                    ExtractedTable(
                        page=i,  # 0-based
                        bbox=bbox,
                        rows=rows,
                    )
                )

            if debug:
                print(
                    f"[ANNEX DEBUG] page {page_number}/{total_pages}: "
                    f"text_len={len(text.strip())}, md_tables={len(md_tables)}, raw_tables={len(raw)}"
                )
                if md_tables:
                    print("[ANNEX DEBUG] first table preview (first 500 chars):")
                    print(md_tables[0][:500])
                    print("-----")

    return PDFStructuredExtraction(
        text_by_page=text_by_page,
        tables=tables,
        meta={
            "pdf_path": str(pdf_path),
            "tables_md_by_page": tables_md_by_page,
        },
    )

table_utils
from __future__ import annotations
from typing import List

def table_to_markdown(rows: List[List[str]]) -> str:
    """
    Convert a table (list of rows) to a Markdown pipe table.
    """
    # normalize cells
    rows = [[(c or "").replace("\n", " ").strip() for c in r] for r in rows if r]
    rows = [r for r in rows if any(c.strip() for c in r)]
    if not rows:
        return ""
    # ensure equal width
    width = max(len(r) for r in rows)
    rows = [r + [""] * (width - len(r)) for r in rows]

    header = rows[0]
    sep = ["---"] * width
    body = rows[1:] if len(rows) > 1 else []

    def line(r: List[str]) -> str:
        return "| " + " | ".join(r) + " |"

    out = [line(header), line(sep)]
    out += [line(r) for r in body]
    return "\n".join(out)

def extract_tables_from_page(page) -> List[str]:
    """
    Extract tables from a pdfplumber page and return Markdown strings.

    Uses line-based detection. If your PDF has "tables" without drawn lines,
    we'll add a text-based fallback later.
    """
    settings = {
        "vertical_strategy": "lines",
        "horizontal_strategy": "lines",
        "intersection_tolerance": 5,
        "snap_tolerance": 3,
        "join_tolerance": 3,
        "edge_min_length": 20,
        "min_words_vertical": 1,
        "min_words_horizontal": 1,
    }

    md_tables: List[str] = []
    try:
        tables = page.find_tables(table_settings=settings)
        for t in tables:
            try:
                rows = t.extract() or []
                md = table_to_markdown(rows)
                if md:
                    md_tables.append(md)
            except Exception:
                continue
    except Exception:
        pass

    return md_tables

def raw_tables_from_page(page) -> List[tuple]:
    """
    Returns raw tables as list of (bbox, rows) using same line-based settings.
    bbox = (x0, top, x1, bottom)
    """
    settings = {
        "vertical_strategy": "lines",
        "horizontal_strategy": "lines",
        "intersection_tolerance": 5,
        "snap_tolerance": 3,
        "join_tolerance": 3,
        "edge_min_length": 20,
        "min_words_vertical": 1,
        "min_words_horizontal": 1,
    }

    out: List[tuple] = []
    try:
        tables = page.find_tables(table_settings=settings)
        for t in tables:
            try:
                rows = t.extract() or []
                if rows and any(any((c or "").strip() for c in r) for r in rows):
                    out.append((t.bbox, rows))
            except Exception:
                continue
    except Exception:
        pass

    return out

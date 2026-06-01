import re
from pathlib import Path
from typing import Dict, Optional
from datetime import datetime
import time
from docx.text.paragraph import Paragraph
from docx import Document
from docx.enum.text import WD_ALIGN_PARAGRAPH, WD_BREAK
from docx.shared import Pt
from docx.oxml.ns import qn
from docx.oxml import OxmlElement
from docx.table import _Cell, Table

from src.message_handler import handle_message
from src.llm_extractor.entity_definitions import ENTITY_MAPPING_NL, ENTITY_MAPPING_EN

NBSP = "\u00A0"
PLACEHOLDER_RE = re.compile(r"<<[^>]+>>")

def _style_run_calibri(run, size_pt: int, bold: bool = True):
    run.font.name = "Calibri"
    run.font.size = Pt(size_pt)
    run.bold = bold

def apply_calibri_style(run):
    run.font.name = "Calibri"
    run.font.size = Pt(10)

def _style_heading(paragraph, level: int):
    """
    level 1 (e.g. '1. PRIJSSTELLING')  -> bold, 10pt
    level 2 (e.g. '1.1. ...')          -> NOT bold, 10pt
    """
    for r in paragraph.runs:
        r.font.name = "Calibri"
        if r._element.rPr is not None and r._element.rPr.rFonts is not None:
            r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")

        r.font.size = Pt(10)
        r.bold = (level == 1)

    pf = paragraph.paragraph_format
    pf.space_before = Pt(0)
    pf.space_after = Pt(4)

def _apply_nl_header(doc: Document, data: dict) -> None:
    if (data.get("_lang") or "nl").lower() != "nl":
        return

    versie = (data.get("Versie Wijziging") or "").strip()
    heading_nr = (versie.split(".")[0] or "1") if versie else "1"
    # 1) Find and rebuild the heading line: CONTRACTWIJZIGING NR X
    target_texts = ["contractwijziging nr", "amendment nr"]
    heading_idx = None
    for i, p in enumerate(doc.paragraphs):
        txt = (p.text or "").strip().lower()
        if any(t in txt for t in target_texts):
            heading_idx = i
            break

    if heading_idx is None:
        return

    p0 = doc.paragraphs[heading_idx]
    p0.text = ""
    p0.runs[:] = []
    # C (20pt, bold)
    r_c = p0.add_run("C")
    _style_run_calibri(r_c, size_pt=20, bold=True)
    # ONTRACTWIJZIGING (14pt, bold)
    r_rest1 = p0.add_run("ONTRACTWIJZIGING ")
    _style_run_calibri(r_rest1, size_pt=14, bold=True)
    # N (20pt, bold)
    r_n = p0.add_run("N")
    _style_run_calibri(r_n, size_pt=20, bold=True)
    # R X (14pt, bold)
    r_rest2 = p0.add_run(f"R {heading_nr}")
    _style_run_calibri(r_rest2, size_pt=14, bold=True)

    # 2) Find the paragraphs "van de", "tussen", "en" 
    van_idx = None
    tussen_idx = None
    en_idx = None

    for i, p in enumerate(doc.paragraphs):
        txt = (p.text or "").strip().lower()
        if txt == "van de" and van_idx is None:
            van_idx = i
        elif txt == "tussen" and tussen_idx is None:
            tussen_idx = i
        elif txt == "en" and en_idx is None:
            en_idx = i

    # helper: next non-empty paragraph after index i
    def _next_nonempty_para(start_i: int) -> Optional[Paragraph]:
        j = start_i + 1
        while j < len(doc.paragraphs):
            if (doc.paragraphs[j].text or "").strip():
                return doc.paragraphs[j]
            j += 1
        return None
    # 3) FORCE "van de", "tussen", "en" to stay 11pt 
    for idx in (van_idx, tussen_idx, en_idx):
        if idx is None:
            continue
        p = doc.paragraphs[idx]
        for r in p.runs:
            r.font.name = "Calibri"
            r.font.size = Pt(11)
            r.bold = False

    # 4) Make ONLY the lines *between* them size 14 
    # line between "van de" and "tussen"  -> contract title
    if van_idx is not None:
        contract_para = _next_nonempty_para(van_idx)
        if contract_para is not None:
            for r in contract_para.runs:
                r.font.name = "Calibri"
                r.font.size = Pt(14)

    # line after "tussen" -> first party
    if tussen_idx is not None:
        party1_para = _next_nonempty_para(tussen_idx)
        if party1_para is not None:
            for r in party1_para.runs:
                r.font.name = "Calibri"
                r.font.size = Pt(14)

    # line after "en" -> second party
    if en_idx is not None:
        party2_para = _next_nonempty_para(en_idx)
        if party2_para is not None:
            for r in party2_para.runs:
                r.font.name = "Calibri"
                r.font.size = Pt(14)

def _split_signer(raw: str):
    if not raw:
        return "", ""

    s = raw.strip()

    # Preferred: "Name, Position"
    if "," in s:
        parts = [p.strip() for p in s.split(",", 1)]
        if len(parts) == 2:
            return parts[0], parts[1]

    # "Name - Position"
    if " - " in s:
        parts = [p.strip() for p in s.split(" - ", 1)]
        if len(parts) == 2:
            return parts[0], parts[1]

    # "Name (Position)"
    m = re.match(r"^(.*?)\s*\((.*?)\)\s*$", s)
    if m:
        return m.group(1).strip(), m.group(2).strip()

    # Fallback for titles without comma
    known_titles = [
        "CIO",
        "CEO",
        "CFO",
        "CTO",
        "COO",
        "Head of IT Procurement",
        "Manager Business Services Procurement",
        "Contract Manager",
        "Procurement Manager",
    ]
    for title in known_titles:
        if s.endswith(title):
            name = s[: -len(title)].strip(" ,-/")
            return name, title

    return s, ""
def _apply_en_signatures(doc, data: dict):
    if (data.get("_lang") or "nl").lower() != "en":
        return

    nn1_raw = data.get("Signer NN 1", "") or ""
    nn2_raw = data.get("Signer NN 2", "") or ""

    nn1_name, nn1_fun = _split_signer(nn1_raw)
    nn2_name, nn2_fun = _split_signer(nn2_raw)

    if not (nn1_name or nn2_name):
        return

    for table in doc.tables:
        has_nn_header = any(
            len(row.cells) >= 2
            and row.cells[0].text.strip() == "NN"
            and row.cells[1].text.strip().startswith("Supplier")
            for row in table.rows
        )
        if not has_nn_header:
            continue

        nn_name_cells = []
        nn_func_cells = []

        for row in table.rows:
            if len(row.cells) < 2:
                continue
            left = row.cells[0].text.strip()
            right = row.cells[1].text.strip()

            if left.startswith("Name:") and right.startswith("Name:"):
                nn_name_cells.append(row.cells[0])
            if left.startswith("Position:") and right.startswith("Position:"):
                nn_func_cells.append(row.cells[0])

        if nn1_name and len(nn_name_cells) >= 1:
            nn_name_cells[0].text = f"Name: {nn1_name}"
        if nn1_fun and len(nn_func_cells) >= 1:
            nn_func_cells[0].text = f"Position: {nn1_fun}"

        if nn2_name and len(nn_name_cells) >= 2:
            nn_name_cells[1].text = f"Name: {nn2_name}"
        if nn2_fun and len(nn_func_cells) >= 2:
            nn_func_cells[1].text = f"Position: {nn2_fun}"

        for row in table.rows:
            for cell in row.cells:
                for p in cell.paragraphs:
                    for r in p.runs:
                        r.font.name = "Calibri"
                        r.font.size = Pt(10)
        break
def _apply_nl_signatures(doc, data: dict):
    if (data.get("_lang") or "nl").lower() != "nl":
        return

    nn1_raw = data.get("Ondertekenaar NN 1", "") or ""
    nn2_raw = data.get("Ondertekenaar NN 2", "") or ""

    nn1_name, nn1_fun = _split_signer(nn1_raw)
    nn2_name, nn2_fun = _split_signer(nn2_raw)

    if not (nn1_name or nn2_name):
        return  # nothing to fill

    for table in doc.tables:
        has_nn_header = any(
            len(row.cells) >= 2
            and row.cells[0].text.strip() == "NN"
            and row.cells[1].text.strip().startswith("Leverancier")
            for row in table.rows
        )
        if not has_nn_header:
            continue

        nn_name_cells = []
        nn_func_cells = []

        for row in table.rows:
            if len(row.cells) < 2:
                continue
            left = row.cells[0].text.strip()
            right = row.cells[1].text.strip()

            if left.startswith("Naam:") and right.startswith("Naam:"):
                nn_name_cells.append(row.cells[0])
            if left.startswith("Functie:") and right.startswith("Functie:"):
                nn_func_cells.append(row.cells[0])

        if nn1_name and len(nn_name_cells) >= 1:
            nn_name_cells[0].text = f"Naam: {nn1_name}"
        if nn1_fun and len(nn_func_cells) >= 1:
            nn_func_cells[0].text = f"Functie: {nn1_fun}"

        if nn2_name and len(nn_name_cells) >= 2:
            nn_name_cells[1].text = f"Naam: {nn2_name}"
        if nn2_fun and len(nn_func_cells) >= 2:
            nn_func_cells[1].text = f"Functie: {nn2_fun}"

        # style table text: size 10, keep Calibri (Body)
        for row in table.rows:
            for cell in row.cells:
                for p in cell.paragraphs:
                    for r in p.runs:
                        r.font.name = "Calibri"
                        r.font.size = Pt(10)


        break

def _style_table(table: Table):
    for row_idx, row in enumerate(table.rows):
        for cell in row.cells:
            for p in cell.paragraphs:
                for r in p.runs:
                    r.font.name = "Calibri"
                    r.font.size = Pt(10)
                    if row_idx == 0:
                        r.bold = True
            cell.vertical_alignment = 1  # CENTER
# -------------------------------------------------------------------
# STYLING HELPERS
# -------------------------------------------------------------------
def _apply_full_grid_borders(table):
    """
    Force a full grid (all borders) on a table, regardless of style.
    """
    tbl = table._element
    tbl_pr = tbl.tblPr
    if tbl_pr is None:
        tbl_pr = OxmlElement("w:tblPr")
        tbl.append(tbl_pr)

    # remove any existing borders
    borders = tbl_pr.find(qn("w:tblBorders"))
    if borders is not None:
        tbl_pr.remove(borders)

    borders = OxmlElement("w:tblBorders")

    for side in ("top", "left", "bottom", "right", "insideH", "insideV"):
        elem = OxmlElement(f"w:{side}")
        elem.set(qn("w:val"), "single")   # single line
        elem.set(qn("w:sz"), "4")         # thickness
        elem.set(qn("w:space"), "0")
        elem.set(qn("w:color"), "auto")
        borders.append(elem)

    tbl_pr.append(borders)

def apply_calibri_style_to_paragraph(paragraph):
    for run in paragraph.runs:
        apply_calibri_style(run)

def _is_number_like(v: Optional[str]) -> bool:
    return bool(v) and bool(re.match(r"^\d+(\.\d+)?$", str(v).strip()))

def bold_terms(paragraph, terms=("OVEREENKOMST", "CONTRACTWIJZIGING", "NR")):
    for run in paragraph.runs:
        for t in terms:
            if t in run.text:
                run.bold = True
                if t == "CONTRACTWIJZIGING":
                    run.font.size = Pt(14)

def clear_highlight(paragraph):
    for run in paragraph.runs:
        if run.font.highlight_color:
            run.font.highlight_color = None

def set_tab_stops(paragraph, position_pt: int = 144):
    """
    Right tab stop for Versie/Datum/Contractnummer paragraphs.
    """
    p_pr = paragraph._element.get_or_add_pPr()

    tabs = p_pr.find(qn("w:tabs"))
    if tabs is not None:
        p_pr.remove(tabs)

    tabs = OxmlElement("w:tabs")
    tab = OxmlElement("w:tab")

    tab.set(qn("w:val"), "right")
    tab.set(qn("w:pos"), str(position_pt * 20))

    tabs.append(tab)
    p_pr.append(tabs)

def update_version_label_paragraphs(doc, versie_val: str, data: Dict[str, str]):
    for para in doc.paragraphs:
        raw = para.text
        text = raw.strip().lower()

        if not text.startswith(("versie", "datum", "contractnummer", "version", "date", "contract number")):
            continue
        if ":" not in raw:
            continue

        label_part = raw.split(":", 1)[0]
        label_lower = label_part.strip().lower()

        if "versie" in label_lower or "version" in label_lower:
            value = versie_val
        elif "datum" in label_lower or "date" in label_lower:
            value = (
                data.get("Document Date")
                or data.get("Amendment Date")
                or datetime.today().strftime("%d-%m-%Y")
            )
        elif "contractnummer" in label_lower or "contract number" in label_lower:
            value = (data.get("Contract Number") or data.get("Contractnummer") or "")
        else:
            continue

        para.text = ""
        set_tab_stops(para, position_pt=288)

        run_label = para.add_run(label_part + ":")
        apply_calibri_style(run_label)

        run_tab = para.add_run("\t")
        apply_calibri_style(run_tab)

        run_val = para.add_run(value)
        apply_calibri_style(run_val)


def _clean_delivery_desc(value: str) -> str:
    text = re.sub(r"\s+", " ", (value or "")).strip(" ,.;:")

    text = re.sub(
        r"^(for\s+the\s+delivery\s+of|for\s+delivery\s+of|delivery\s+of|the\s+delivery\s+of)\s+",
        "",
        text,
        flags=re.IGNORECASE,
    )

    text = re.sub(
        r"^(voor\s+de\s+levering\s+van|voor\s+levering\s+van|levering\s+van|de\s+levering\s+van)\s+",
        "",
        text,
        flags=re.IGNORECASE,
    )

    return text.strip(" ,.;:")

def _build_placeholder_mapping(data: Dict[str, Optional[str]], lang: str) -> Dict[str, str]:
    """
    Build mapping: "<<TOKEN>>" -> value using ENTITY_MAPPING and generic placeholders.
    """
    mapping: Dict[str, str] = {}
    entity_map = ENTITY_MAPPING_EN if lang == "en" else ENTITY_MAPPING_NL

    # From entity mappings (e.g. "NN Entiteit" -> "NN_ENTITY" -> "<<NN_ENTITY>>")
    for entity_key, token in entity_map.items():
        val = data.get(entity_key)
        if isinstance(val, str):
            val = val.strip()
        if val:
            mapping[f"<<{token}>>"] = val
            mapping[f"<< {token}>>"] = val  # tolerate an extra space

    # Generic / explicit placeholders
    today = datetime.today().strftime("%d-%m-%Y")

    document_date = (
        data.get("Document Date")
        or data.get("Amendment Date")
        or today
    )

    agreement_date = (
        data.get("Agreement Date")
        or data.get("Datum Overeenkomst")
        or ""
    )

    contractnummer = (data.get("Contract Number") or data.get("Contractnummer") or "")
    ingangsdatum = (data.get("Effective Date") or data.get("Ingangsdatum") or "")

    mapping["<<AMENDMENT_DATE>>"] = document_date
    mapping["<<datum>>"] = document_date
    mapping["<<DATE>>"] = document_date
    mapping["<<AGREEMENT_DATE>>"] = agreement_date
    mapping["<<datum_overeenkomst>>"] = agreement_date
    mapping["<<nummer>>"] = contractnummer
    mapping["<<INGANGSDATUM>>"] = ingangsdatum

    # EN defaults
    mapping.setdefault("<<XXX_NR>>", "1")
    mapping.setdefault("<< XXX_NR>>", "1")  # tolerate space

    # Make sure contract number token is filled even if ENTITY_MAPPING missed it
    cn = (data.get("Contract Number") or data.get("Contractnummer") or "").strip()
    if cn:
        mapping["<<CONTRACT_NUMBER>>"] = cn
        mapping["<< CONTRACT_NUMBER>>"] = cn
    
    if lang == "en":
        delivery_desc = (
            data.get("Delivery Description Short")
            or data.get("Delivery Description")
            or ""
        ).strip()

        delivery_desc = re.sub(
            r"^(for\s+the\s+)?delivery\s+of\s+",
            "",
            delivery_desc,
            flags=re.IGNORECASE,
        ).strip()

        mapping["<<DELIVERY_DESC>>"] = delivery_desc
        mapping["<< XXX_DELIVERY>>"] = delivery_desc
    else:
        delivery_desc = (
            data.get("Omschrijving Levering Kort")
            or data.get("Omschrijving Levering")
            or ""
        ).strip()

        delivery_desc = re.sub(
            r"^(voor\s+de\s+)?levering\s+van\s+",
            "",
            delivery_desc,
            flags=re.IGNORECASE,
        ).strip()

        mapping["<<XXX_DELIVERY>>"] = delivery_desc
        mapping["<< XXX_DELIVERY>>"] = delivery_desc

    
    mapping["<<SIGNER_NN_1>>"] = (data.get("Signer NN 1") or "").strip()
    mapping["<< SIGNER_NN_1>>"] = mapping["<<SIGNER_NN_1>>"]
    mapping["<<SIGNER_NN_2>>"] = (data.get("Signer NN 2") or "").strip()
    mapping["<< SIGNER_NN_2>>"] = mapping["<<SIGNER_NN_2>>"]

    return mapping

def _replace_in_paragraph_runs(para: Paragraph, mapping: Dict[str, str]) -> bool:
    changed = False
    for run in para.runs:
        old = run.text
        new = _replace_placeholders_in_text(old, mapping)
        if new != old:
            run.text = new
            changed = True
    return changed

def _replace_placeholders_in_text(text: str, mapping: Dict[str, str]) -> str:
    if not text:
        return text

    new = text
    # Simple string replace for all known placeholders
    for ph, val in mapping.items():
        new = new.replace(ph, val)

    # Remove any leftover "<<...>>" placeholders (instructions etc.)
    new = PLACEHOLDER_RE.sub("", new)
    return new

def _replace_placeholders_in_document(doc: Document, mapping: Dict[str, str], lang: str):
    # Body paragraphs
    for para in doc.paragraphs:
        changed = _replace_in_paragraph_runs(para, mapping)

        if ("<<" in (para.text or "")) and PLACEHOLDER_RE.search(para.text or ""):
            old = para.text
            new = _replace_placeholders_in_text(old, mapping)
            if new != old:
                para.text = new
                changed = True

        if changed:
            clear_highlight(para)
            apply_calibri_style_to_paragraph(para)
            clear_highlight(para)

    # Tables
    for table in doc.tables:
        for row in table.rows:
            for cell in row.cells:
                for para in cell.paragraphs:
                    changed = _replace_in_paragraph_runs(para, mapping)

                    if ("<<" in (para.text or "")) and PLACEHOLDER_RE.search(para.text or ""):
                        old = para.text
                        new = _replace_placeholders_in_text(old, mapping)
                        if new != old:
                            para.text = new
                            changed = True

                    if changed:
                        clear_highlight(para)
                        apply_calibri_style_to_paragraph(para)
                        clear_highlight(para)
# -------------------------------------------------------------------
# TABLE HELPERS (FOR ANNEXES)
# -------------------------------------------------------------------
ZERO_WIDTH = ["\u200b", "\u200c", "\u200d", "\ufeff", "\u00ad"]  # zwsp, zwnj, zwj, bom, soft hyphen

def _clean_cell_text_raw(t: str) -> str:
    if not t:
        return ""

    # remove invisible break chars
    for z in ZERO_WIDTH:
        t = t.replace(z, "")

    # normalize linebreaks
    t = t.replace("\r\n", "\n").replace("\r", "\n")
    # join intra-word newlines: "Functi\ne" -> "Functie"
    t = re.sub(r"(?<=\w)\n(?=\w)", "", t)

    # collapse many newlines/spaces
    t = re.sub(r"\n{3,}", "\n\n", t)
    t = re.sub(r"[ \t]{2,}", " ", t)

    return t.strip()

def _set_cell_text_with_bullets(cell: _Cell, text: str):
    text = _clean_cell_text_raw(text)

    if "•" not in text:
        cell.text = text
        return

    parts = [p.strip() for p in text.split("•")]
    lead = parts[0]
    bullets = [p for p in parts[1:] if p]

    cell.text = ""

    p0 = cell.paragraphs[0]
    r0 = p0.add_run(lead)
    r0.font.name = "Calibri"
    r0.font.size = Pt(10)
    r0.bold = False

    for b in bullets:
        p = cell.add_paragraph()
        try:
            p.style = "List Bullet"
            run = p.add_run(b)
        except Exception:
            run = p.add_run("• " + b)

        run.font.name = "Calibri"
        run.font.size = Pt(10)
        run.bold = False

def _find_master_table(doc: Document, marker: str = "Licentie omschrijving") -> Optional[Table]:
    """
    Find the 'master' table whose first cell contains a marker text,
    and use its style / structure as reference.
    Put such a hidden table in the .docx template.
    """
    for table in doc.tables:
        try:
            if marker.lower() in table.cell(0, 0).text.lower():
                return table
        except IndexError:
            continue
    return None

def _build_table_from_pipe_block(
    document: Document,
    pipe_lines: list[str],
    master_table: Table | None,
) -> Table | None:

    lines = [ln.strip() for ln in pipe_lines if ln.strip()]
    if len(lines) < 2:
        return None

    header_line = lines[0]
    data_lines = lines[2:] if len(lines) > 2 else []

    header_cells = [c.strip() for c in header_line.split("|")[1:-1]]
    n_cols = len(header_cells)
    if n_cols == 0:
        return None

    n_rows = 1 + len(data_lines)
    table = document.add_table(rows=n_rows, cols=n_cols)

    if master_table is not None:
        table.style = master_table.style
    else:
        try:
            table.style = "Table Grid"
        except KeyError:
            pass  # ignore if style not present

    # force full borders regardless of style
    _apply_full_grid_borders(table)

    # fill header
    for c_idx, text in enumerate(header_cells):
        table.cell(0, c_idx).text = _clean_cell_text_raw(text)


    # fill data rows...
    for r_offset, line in enumerate(data_lines, start=1):
        cells = [c.strip() for c in line.split("|")[1:-1]]
        if len(cells) < n_cols:
            cells += [""] * (n_cols - len(cells))
        elif len(cells) > n_cols:
            cells = cells[:n_cols]
        for c_idx, text in enumerate(cells):
            _set_cell_text_with_bullets(table.cell(r_offset, c_idx), text)
    return table

def _insert_page_break(document: Document):
    paragraph = document.add_paragraph()
    run = paragraph.add_run()
    run.add_break(WD_BREAK.PAGE)

def _insert_annex_block(document: Document, annex_number: int, title: str, body: str):

    # ---------------------------
    # Local helpers
    # ---------------------------
    def _looks_like_address_line(t: str) -> bool:
        tl = (t or "").strip().lower()
        # NL address-ish keywords
        if re.search(r"\b(postbus|t\.n\.v\.|den haag|amersfoort|rotterdam|utrecht|eindhoven|postadres)\b", tl):
            return True
        # Postcode like 1234 AB or 1234AB
        if re.search(r"\b\d{4}\s?[A-Z]{2}\b", (t or "").strip()):
            return True
        # If line contains digits and typical address words
        if re.search(r"\b\d+\b", (t or "").strip()) and re.search(
            r"\b(straat|laan|weg|plein|gracht|postbus|nr\.|nummer)\b", tl
        ):
            return True
        return False

    def _is_short_allcaps_heading(t: str) -> bool:
        """
        Decide if ALL-CAPS line is a *real* heading:
        - no digits (prevents '2509 DEN HAAG')
        - not address-like
        - short enough
        - either multiple words or long enough single word
        """
        t = (t or "").strip()
        if not t:
            return False
        if not t.isupper():
            return False
        if any(ch.isdigit() for ch in t):
            return False
        if _looks_like_address_line(t):
            return False
        if len(t) > 60:
            return False

        words = t.split()
        # avoid single short shouty words like "NN" becoming a header
        if len(words) == 1 and len(t) < 12:
            return False
        return True

    def _looks_like_table_line(t: str) -> bool:
        st = (t or "").strip()
        # pipe table
        if st.startswith("|") and st.endswith("|"):
            return True
        # tab-separated table row (common in the extracted text)
        if st.count("\t") >= 2:
            return True
        return False
    # ---------------------------
    # Page break between annexes
    # ---------------------------
    if annex_number > 1:
        _insert_page_break(document)
    # ---------------------------
    # Annex header: ANNEX X
    # ---------------------------
    p_ann = document.add_paragraph()
    p_ann.alignment = WD_ALIGN_PARAGRAPH.CENTER
    r_ann = p_ann.add_run(f"ANNEX {annex_number}")
    r_ann.font.name = "Calibri"
    if r_ann._element.rPr is not None and r_ann._element.rPr.rFonts is not None:
        r_ann._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
    r_ann.font.size = Pt(14)
    r_ann.bold = True
    p_ann.paragraph_format.space_before = Pt(0)
    p_ann.paragraph_format.space_after = Pt(3)
    
    # Annex title line
    p_title = document.add_paragraph()
    p_title.alignment = WD_ALIGN_PARAGRAPH.CENTER
    r_title = p_title.add_run(title)
    r_title.font.name = "Calibri"
    if r_title._element.rPr is not None and r_title._element.rPr.rFonts is not None:
        r_title._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
    r_title.font.size = Pt(14)
    r_title.bold = True
    p_title.paragraph_format.space_before = Pt(0)
    p_title.paragraph_format.space_after = Pt(10)
   
    # Body render
    body = body or ""

    lines = body.splitlines()
    i = 0
    n = len(lines)

    master_table = _find_master_table(document)

    while i < n:
        line = lines[i]
        stripped = (line or "").strip()
        # ---------------------------
        # Pipe table block
        if stripped.startswith("|") and stripped.endswith("|"):
            pipe_block = []
            while i < n:
                s2 = (lines[i] or "").strip()
                if not (s2.startswith("|") and s2.endswith("|")):
                    break
                pipe_block.append(lines[i])
                i += 1

            tbl = _build_table_from_pipe_block(document, pipe_block, master_table)

            if tbl is not None:
                _style_table(tbl)
                # Force Calibri 10 in table
                for row in tbl.rows:
                    for cell in row.cells:
                        for p in cell.paragraphs:
                            for r in p.runs:
                                r.font.name = "Calibri"
                                if r._element.rPr is not None and r._element.rPr.rFonts is not None:
                                    r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
                                r.font.size = Pt(10)

            # small spacing after table
            p_sp = document.add_paragraph("")
            p_sp.paragraph_format.space_before = Pt(2)
            p_sp.paragraph_format.space_after = Pt(6)
            continue
        # ---------------------------
        # Blank line handling
        if not stripped:
            # keep at most one blank paragraph for readability
            prev = (lines[i - 1].strip() if i > 0 else "")
            if prev:
                p_blank = document.add_paragraph("")
                p_blank.paragraph_format.space_before = Pt(0)
                p_blank.paragraph_format.space_after = Pt(6)
            i += 1
            continue
      
        # Normal paragraph
        p = document.add_paragraph()
        r = p.add_run(stripped)
        r.font.name = "Calibri"
        if r._element.rPr is not None and r._element.rPr.rFonts is not None:
            r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
        r.font.size = Pt(10)
        r.bold = False

        p.paragraph_format.space_before = Pt(0)
        p.paragraph_format.space_after = Pt(4)

        text = stripped
        # ---------------------------
        # Heading/subheading styling
        # Major section: "2. TITLE"
        # Top-level: "1. TITLE"
        if re.match(r"^\d+\.\s+\S", text) and not re.match(r"^\d+\.\d+", text):
            _style_heading(p, level=1)

        # Sub-level: "1.1." / "1.1.1." etc
        elif re.match(r"^\d+(?:\.\d+)+\.\s*\S", text) or re.match(r"^\d+(?:\.\d+)+\s+\S", text):
            _style_heading(p, level=2)
        i += 1

def normalize_annex_numbering(text: str) -> str:
    """
    Deterministically enforces:
    1. Top-level sections: 1., 2., 3.
    2. Subsections: X.1, X.2, ...
    3. Unlimited depth: X.Y.Z
    4. No dependency on caps, language, or wording
    """

    lines = [l.rstrip() for l in text.splitlines()]
    out = []

    section = 0
    subsection_stack = []

    for line in lines:
        stripped = line.strip()

        if not stripped:
            out.append("")
            continue

        # TOP LEVEL: "1. TITLE"
        if re.match(r"^\d+\.\s+", stripped):
            section += 1
            subsection_stack = []
            title = re.sub(r"^\d+\.\s+", "", stripped)
            out.append(f"{section}. {title}")
            continue

        # SUBSECTION: "1.1", "1.1.1", etc.
        if re.match(r"^\d+(\.\d+)+\s+", stripped):
            depth = stripped.count(".")
            while len(subsection_stack) < depth:
                subsection_stack.append(0)
            subsection_stack[depth - 1] += 1
            subsection_stack = subsection_stack[:depth]

            num = ".".join([str(section)] + [str(n) for n in subsection_stack])
            title = re.sub(r"^\d+(\.\d+)+\s+", "", stripped)
            out.append(f"{num} {title}")
            continue

        # NORMAL PARAGRAPH
        out.append(stripped)

    return "\n".join(out)

def _clean_annex_body(text: str) -> str:
    """
    Remove duplicate ANNEX / BIJLAGE headers and markdown headings
    from annex body before rendering.
    """
    if not text:
        return text

    lines = text.splitlines()
    cleaned = []

    for line in lines:
        l = line.strip()

        # Remove ANNEX headers
        if re.match(r"^ANNEX\s+\d+", l, re.IGNORECASE):
            continue
        # Remove BIJLAGE headers (any variant)
        if re.match(r'^BIJLAGE\s+["“].+["”]', l, re.IGNORECASE):
            continue
        # Remove SCHEDULE headers inside body (since renderer already adds them)
        if re.match(r"^SCHEDULE\s+['\"“].+['\"”]", l, re.IGNORECASE):
            continue

        # Remove markdown-style headers
        if l.startswith(("###", "####", "#####")):
            continue

        cleaned.append(line)

    # Trim leading empty lines
    while cleaned and not cleaned[0].strip():
        cleaned.pop(0)

    return "\n".join(cleaned)

def _insert_annexes_from_data(doc: Document, data: Dict[str, Optional[str]]):
    lang = (data.get("_lang") or "nl").lower()
    annex_number = 1

    # ---------------- EN path ----------------
    if lang == "en":
        ordered = [
            ("Schedule Services Updated", 'SCHEDULE "SERVICES" (UPDATED)'),
            ("Schedule Finance Updated", 'SCHEDULE "FINANCE" (UPDATED)'),
            ("Schedule Governance & Communication Updated", 'SCHEDULE "GOVERNANCE & COMMUNICATION" (UPDATED)'),
        ]

        for key, title in ordered:
            value = data.get(key)
            if not isinstance(value, str) or not value.strip():
                continue

            value = value.strip()
            if value.startswith("```"):
                value = "\n".join(value.splitlines()[1:])
            if value.endswith("```"):
                value = "\n".join(value.splitlines()[:-1])

            # DEBUG
            # print(f"\n[ANNEX DEBUG] key={key} title={title}")
            # print("[ANNEX DEBUG] BEFORE clean len=", len(value))
            # print("[ANNEX DEBUG] BEFORE clean preview:\n", value[:800])

            clean_body = _clean_annex_body(value)  # ✅ clean here

            # print("[ANNEX DEBUG] AFTER clean len=", len(clean_body))
            # print("[ANNEX DEBUG] AFTER clean preview:\n", clean_body[:800])
            _insert_annex_block(doc, annex_number, title, clean_body.strip())
            annex_number += 1

        return

    # ---------------- NL path ----------------
    ALLOWED_NL_ANNEX_KEYS = {
        "Bijlage Financieel Nieuw",
        "Bijlage Governance & Communicatie Nieuw",
        "Bijlage Software as a Service Nieuw",
        "Bijlage Implementatiediensten Nieuw",
        "Bijlage Diensten Nieuw",
    }

    for key in sorted(data.keys()):
        if key not in ALLOWED_NL_ANNEX_KEYS:
            continue

        value = data.get(key)
        if not isinstance(value, str) or not value.strip():
            continue

        title_base = (
            key.replace("Bijlage ", "")
            .replace(" Nieuw", "")
            .replace(" Definitief", "")
            .upper()
        )
        
        clean_body = _clean_annex_body(value)

        _insert_annex_block(
            doc,
            annex_number,
            f'BIJLAGE "{title_base}" (GEWIJZIGD)',
            clean_body.strip(),
        )
        annex_number += 1

def _delete_paragraph(paragraph: Paragraph) -> None:
    """
    Remove a paragraph from the document.
    Works both in body and in table cells.
    """
    p = paragraph._element
    parent = p.getparent()
    if parent is not None:
        parent.remove(p)

def _insert_paragraph_after(paragraph: Paragraph, text: str = "") -> Paragraph:
    """
    Insert a new paragraph *after* the given one and return it.
    """
    new_p = OxmlElement("w:p")
    paragraph._p.addnext(new_p)
    new_para = Paragraph(new_p, paragraph._parent)
    if text:
        run = new_para.add_run(text)
        apply_calibri_style(run)
    return new_para
def _compute_annex_numbers(data: Dict[str, Optional[str]]) -> Dict[str, int]:
    """
    Returns a mapping like:
        {"Financiën": 1, "Governance & Communicatie": 2, ...}
    using the SAME logic as _insert_annexes_from_data
    (only non-empty '* Nieuw' / '* Definitief' fields).
    """
    annex_number = 1
    result: Dict[str, int] = {}

    for key in sorted(data.keys()):
        if not key.startswith("Bijlage "):
            continue
        if not (key.endswith(" Nieuw") or key.endswith(" Definitief")):
            continue

        value = data.get(key)
        if not isinstance(value, str) or not value.strip():
            # I skip empty annexes – they are not inserted 
            continue

        title_base = (
            key.replace("Bijlage ", "")
               .replace(" Nieuw", "")
               .replace(" Definitief", "")
               .strip()
        )
        if key == "Schedule Finance Updated":
            display_name = "Finance"

        # Normalise internal names → user-visible bijlage names
        if key == "Bijlage Financieel Nieuw":
            display_name = "Financiën"
        elif "Governance & Communicatie" in key:
            display_name = "Governance & Communicatie"
        else:
            display_name = title_base

        if display_name not in result:
            result[display_name] = annex_number
            annex_number += 1

    return result

def _build_wijzigingen_section_lines(data: Dict[str, Optional[str]]) -> list[str]:
    lines: list[str] = []

    lang = (data.get("_lang") or "nl").lower()

    # EN: simple insertion from Changes Summary
    if lang == "en":
        lines = []

        services_updated = (data.get("Schedule Services Updated") or "").strip()
        finance_updated = (data.get("Schedule Finance Updated") or "").strip()
        ext_years = (data.get("Extension Years") or "").strip()
        ext_months = (data.get("Extension Months") or "").strip()
        budget = (data.get("Budget Increase Amount") or "").strip()
        end_date = (data.get("End Date") or "").strip()

        if services_updated or finance_updated:
            lines.append("2.2. Clause 4.1 of the agreement is extended with the following clause:")

            table_or_text = services_updated or finance_updated
            for line in table_or_text.splitlines():
                if line.strip():
                    lines.append(line.strip())

        next_no = 3

        if budget:
            lines.append(
                f"2.{next_no}. The budget for the period of the extension is capped at EUR {budget} and should not be exceeded without prior written approval of NN."
            )
            next_no += 1

        if ext_years and end_date:
            lines.append(
                f"2.{next_no}. The term of the Agreement will be extended with {ext_years} year(s) and will therefore end on {end_date}."
            )
        elif ext_months and end_date:
            lines.append(
                f"2.{next_no}. The term of the Agreement will be extended with {ext_months} months and will therefore end on {end_date}."
            )
        elif end_date:
            lines.append(
                f"2.{next_no}. The term of the Agreement is extended and will therefore end on {end_date}."
            )

        return lines

    """
    Build the concrete text lines for 2.2, 2.3, ... based on:
      - data["Ingangsdatum"]
      - which "* Nieuw" annex fields are non-empty
      - annex numbering from _compute_annex_numbers(data)
    """
    lines: list[str] = []

    ingangsdatum = (data.get("Ingangsdatum") or "").strip()

    # 1) 2.2: go-live date from Implementatiediensten
    current_number = 2
    if ingangsdatum:
        lines.append(
            f"2.{current_number}. Artikel 1.1 van de bijlage “Implementatiediensten” krijgt een andere startdatum. "
            f"De zin over de startdatum zal daarbij luiden als volgt: “De go-live datum is op {ingangsdatum}.”"
        )
        current_number += 1

    # 2) Determine which bijlagen are actually replaced
    annex_numbers = _compute_annex_numbers(data)

    changed_bijlagen: set[str] = set()

    # Financial annex → "Financiën"
    if (data.get("Bijlage Financieel Nieuw") or "").strip():
        changed_bijlagen.add("Financiën")

    # Governance & Communicatie
    if (data.get("Bijlage Governance & Communicatie Nieuw") or "").strip():
        changed_bijlagen.add("Governance & Communicatie")

    # Order by annex number so text (Annex N) matches attachment order
    for bijlage_name in sorted(
        changed_bijlagen, key=lambda name: annex_numbers.get(name, 999)
    ):
        annex_no = annex_numbers.get(bijlage_name, 1)
        lines.append(
            f"2.{current_number}. Bijlage “{bijlage_name}” bij de Overeenkomst wordt in zijn geheel vervangen "
            f"door een nieuwe versie van die Bijlage, die aan deze Contractwijziging is gehecht als Annex {annex_no}."
        )
        current_number += 1

    return lines

def _apply_wijzigingen_section(doc: Document, data: Dict[str, Optional[str]]) -> None:
    """
    Replace the language-specific placeholder with concrete lines.

    NL template uses: <<WIJZIGINGEN_BLOCK>>
    EN template uses: <<AMENDMENTS_BLOCK>>

    First use extracted text from:
      - NL: data["Wijzigingen"]
      - EN: data["Changes Summary"]

    If empty, fall back to deterministic generated lines from
    _build_wijzigingen_section_lines(data).
    """
    lang = (data.get("_lang") or "nl").lower()
    placeholder = "<<AMENDMENTS_BLOCK>>" if lang == "en" else "<<WIJZIGINGEN_BLOCK>>"

    if lang == "en":
        raw_block = (data.get("Changes Summary") or "").strip()
    else:
        raw_block = (data.get("Wijzigingen") or "").strip()

    if raw_block:
        new_lines = [line.strip() for line in raw_block.splitlines() if line.strip()]
    else:
        new_lines = _build_wijzigingen_section_lines(data)

    wijz_block_para: Optional[Paragraph] = None
    for p in doc.paragraphs:
        if placeholder in (p.text or ""):
            wijz_block_para = p
            break

    if wijz_block_para is None:
        return

    if not new_lines:
        _delete_paragraph(wijz_block_para)
        return

    last = wijz_block_para
    for line in new_lines:
        last = _insert_paragraph_after(last, line)
        apply_calibri_style_to_paragraph(last)

    _delete_paragraph(wijz_block_para)


    # print("[WIJZ DEBUG]  Inserted lines and removed placeholder.")
    # print("[WIJZ DEBUG] === _apply_wijzigingen_section END ===")

def _apply_en_frontpage(doc: Document, data: Dict[str, Optional[str]]) -> None:
    if (data.get("_lang") or "nl").lower() != "en":
        return

    def _next_nonempty_idx(start_i: int) -> Optional[int]:
        j = start_i + 1
        while j < len(doc.paragraphs):
            if (doc.paragraphs[j].text or "").strip():
                return j
            j += 1
        return None

    def _prev_nonempty_idx(start_i: int) -> Optional[int]:
        j = start_i - 1
        while j >= 0:
            if (doc.paragraphs[j].text or "").strip():
                return j
            j -= 1
        return None

    def _set_para_text_single_run(p: Paragraph, text: str, size: int, bold: bool, align_left: bool = True):
        p.text = ""
        r = p.add_run(text)
        r.font.name = "Calibri"
        if r._element.rPr is not None and r._element.rPr.rFonts is not None:
            r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
        r.font.size = Pt(size)
        r.bold = bold
        if align_left:
            p.alignment = WD_ALIGN_PARAGRAPH.LEFT

    def _set_frame_line(p: Paragraph, ref: Paragraph):
        p.text = ""
        r = p.add_run(frame)
        r.font.name = "Calibri"
        if r._element.rPr is not None and r._element.rPr.rFonts is not None:
            r._element.rPr.rFonts.set(qn("w:eastAsia"), "Calibri")
        r.font.size = Pt(10)
        r.bold = False

        # align exactly like the Version/Date/Contract lines
        p.alignment = WD_ALIGN_PARAGRAPH.LEFT
        p.paragraph_format.left_indent = ref.paragraph_format.left_indent
        p.paragraph_format.first_line_indent = ref.paragraph_format.first_line_indent
        p.paragraph_format.space_before = Pt(0)
        p.paragraph_format.space_after = Pt(0)

    # AMENDMENT <<XXX_NR>>  -> AMENDMENT {nr} (14 bold, LEFT)
    amend_nr = (
        (data.get("Amendment Version") or data.get("Versie Wijziging") or "1.0").strip()
    )
    heading_idx = None
    for i, p in enumerate(doc.paragraphs):
        if (p.text or "").strip().upper().startswith("AMENDMENT"):
            heading_idx = i
            break
    if heading_idx is not None:
        _set_para_text_single_run(doc.paragraphs[heading_idx], f"AMENDMENT {amend_nr}", 14, True, True)

    # "<<TITLE>> AGREEMENT" -> 2 lines: {TITLE} (bold 14), "AGREEMENT" (bold 14) and LEFT
    title_val = (data.get("Agreement Title") or "").strip()

    title_idx = None
    if title_val:
        for i, p in enumerate(doc.paragraphs):
            t = (p.text or "")
            if (title_val in t) and ("AGREEMENT" in t.upper()):
                title_idx = i
                break

    if title_idx is not None:
        p_title = doc.paragraphs[title_idx]
        _set_para_text_single_run(p_title, title_val, 14, True, True)

        p_ag = _insert_paragraph_after(p_title, "")

        # copy the exact indent/spacing from the title paragraph
        p_ag.paragraph_format.left_indent = p_title.paragraph_format.left_indent
        p_ag.paragraph_format.first_line_indent = p_title.paragraph_format.first_line_indent
        p_ag.paragraph_format.space_before = p_title.paragraph_format.space_before
        p_ag.paragraph_format.space_after = p_title.paragraph_format.space_after

        _set_para_text_single_run(p_ag, "AGREEMENT", 14, True, True)

    # Between / Party lines: LEFT; parties bold 14
    between_idx = None
    and_idx = None
    for i, p in enumerate(doc.paragraphs):
        txt = (p.text or "").strip().lower()
        if txt == "between" and between_idx is None:
            between_idx = i
        elif txt == "and" and and_idx is None:
            and_idx = i

    if between_idx is not None:
        doc.paragraphs[between_idx].alignment = WD_ALIGN_PARAGRAPH.LEFT
        apply_calibri_style_to_paragraph(doc.paragraphs[between_idx])

        nn_i = _next_nonempty_idx(between_idx)
        if nn_i is not None:
            _set_para_text_single_run(doc.paragraphs[nn_i], (data.get("NN Entity") or "").strip(), 14, True, True)

    if and_idx is not None:
        doc.paragraphs[and_idx].alignment = WD_ALIGN_PARAGRAPH.LEFT
        apply_calibri_style_to_paragraph(doc.paragraphs[and_idx])

        sup_i = _next_nonempty_idx(and_idx)
        if sup_i is not None:
            _set_para_text_single_run(doc.paragraphs[sup_i], (data.get("Supplier Entity") or "").strip(), 14, True, True)

    # Ensure the two underline "frame" lines exist around the Version/Date/Contract number block
    frame = "____________________________________________"

    version_idx = None
    for i, p in enumerate(doc.paragraphs):
        if (p.text or "").strip().lower().startswith("version:"):
            version_idx = i
            break

    if version_idx is not None:
        top_i = _prev_nonempty_idx(version_idx)
        bot_i = None

        # bottom line = first non-empty after the 3 label lines
        # (Version / Date / Contract number)
        bot_search_start = version_idx
        for _ in range(6):
            ni = _next_nonempty_idx(bot_search_start)
            if ni is None:
                break
            if (doc.paragraphs[ni].text or "").strip().lower().startswith(("version:", "date:", "contract number:")):
                bot_search_start = ni
                continue
            bot_i = ni
            break

        # TOP frame
        ref = doc.paragraphs[version_idx]
        if top_i is None or frame not in (doc.paragraphs[top_i].text or ""):
            anchor = doc.paragraphs[version_idx - 1] if version_idx > 0 else doc.paragraphs[version_idx]
            p_top = _insert_paragraph_after(anchor, "")
            _set_frame_line(p_top, ref)
        else:
            _set_frame_line(doc.paragraphs[top_i], ref)

        # BOTTOM frame
        ref = doc.paragraphs[version_idx]

        if bot_i is None or frame not in (doc.paragraphs[bot_i].text or ""):
            cn_idx = None
            for i in range(version_idx, min(version_idx + 10, len(doc.paragraphs))):
                if (doc.paragraphs[i].text or "").strip().lower().startswith("contract number:"):
                    cn_idx = i
                    break

            anchor = doc.paragraphs[cn_idx] if cn_idx is not None else doc.paragraphs[version_idx]
            p_bot = _insert_paragraph_after(anchor, "")
            _set_frame_line(p_bot, ref)
        else:
            _set_frame_line(doc.paragraphs[bot_i], ref)

def _remove_blank_paragraphs_before_signature_table(doc: Document) -> None:
    signature_table = None

    for table in doc.tables:
        table_text = "\n".join(cell.text for row in table.rows for cell in row.cells)
        low = table_text.lower()

        if (
            ("nn" in low and "supplier" in low)
            or ("nn" in low and "leverancier" in low)
        ):
            signature_table = table
            break

    if signature_table is None:
        return

    tbl_el = signature_table._element
    prev = tbl_el.getprevious()

    while prev is not None and prev.tag == qn("w:p"):
        para = Paragraph(prev, doc)
        text = (para.text or "").strip()

        has_page_break = bool(prev.xpath(".//w:br[@w:type='page']"))

        if text or not has_page_break:
            break

        to_remove = prev
        prev = prev.getprevious()
        to_remove.getparent().remove(to_remove)
# MAIN ENTRYPOINT
def render_amendment_template(
    template_path: Path | str,
    output_path: Path | str,
    info: Dict[str, Optional[str]],
) -> None:
    try:
        t0 = time.perf_counter()

        if isinstance(info, dict) and "final" in info and isinstance(info["final"], dict):
            base_data = info["final"]
        else:
            base_data = info

        data: Dict[str, Optional[str]] = {
            k: (v.strip() if isinstance(v, str) else v)
            for k, v in base_data.items()
        }

        lang = (data.get("_lang") or info.get("_lang") or "nl").lower()

        
        today = datetime.today().strftime("%d-%m-%Y")

        today = datetime.today().strftime("%d-%m-%Y")
        data["Document Date"] = today

        if lang == "en":
            versie_val = (data.get("Amendment Version") or "").strip()
            if not _is_number_like(versie_val):
                versie_val = "1.0"
            data["Amendment Version"] = versie_val
        else:
            versie_val = (data.get("Versie Wijziging") or "").strip()
            if not _is_number_like(versie_val):
                versie_val = "1.0"
            data["Versie Wijziging"] = versie_val


        doc = Document(str(template_path))
        Path(output_path).parent.mkdir(parents=True, exist_ok=True)

        # NEW ORDER: first build the WIJZIGINGEN section (while placeholder still exists)
        _apply_wijzigingen_section(doc, data)

        # Then replace all placeholders (<<dd-mm-jjjj>>, entities, etc.)
        placeholder_mapping = _build_placeholder_mapping(data, lang)
        _replace_placeholders_in_document(doc, placeholder_mapping, lang)
        # Fix versie/datum/contractnummer header lines
        update_version_label_paragraphs(doc, versie_val, data)
        _apply_nl_header(doc, data)
        _apply_nl_signatures(doc, data)

        _apply_en_frontpage(doc, data)
        _apply_en_signatures(doc, data)
        # Insert annexes from "* Nieuw"/"* Definitief"
        _insert_annexes_from_data(doc, data)

        _remove_blank_paragraphs_before_signature_table(doc)

        doc.save(str(output_path))
        handle_message(f" Amendment document successfully saved → {output_path}", style="green")
        elapsed = time.perf_counter() - t0
        handle_message(f"⏱ render_amendment_template took {elapsed:.2f} seconds", style="yellow")

    except Exception:
        import traceback
        traceback.print_exc()
        raise

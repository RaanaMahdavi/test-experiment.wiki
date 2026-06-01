import os
import base64
import requests
import pandas as pd
import streamlit as st

from dotenv import load_dotenv
from ui_messages import UIStrings
from ui_feedback import fatal_user, safe_exception, user_success, user_warning, user_info

UI = UIStrings()
load_dotenv()

LOCAL_API_URL = "http://127.0.0.1:8000"

HTTP = requests.Session()
HTTP.trust_env = False

HIDDEN_KEYS = {
    "docs_meta",
    "chunks",
    "mode",
    "output_blob",
    "needs_validation",
    "case_id",
    "Impacted Schedules",
    "impacted_schedules",
    "impacted schedules",
    "_docs_meta",
    "_chunks",
    "_mode",
    "_output_blob",
    "_needs_validation",
    "_case_id",
    "Inline Finance Table",
    "Inline Financiele Tabel",
    "Has Schedule Services",
    "Has Schedule Finance",
    "Has Schedule Governance & Communication",
    "Has Schedule SaaS",
    "Has Schedule Implementation Services",
    "Heeft Bijlage Diensten",
    "Heeft Bijlage Financieel",
    "Heeft Bijlage Governance & Communicatie",
    "Heeft Bijlage Software as a Service",
    "Heeft Bijlage Implementatiediensten",
    "Changes Summary",
    "Wijzigingen",
}


def call_local_extract(uploaded_pdf, uploaded_msg, uploaded_prev=None) -> dict:
    files = {
        "contract_file": (
            uploaded_pdf.name,
            uploaded_pdf.getvalue(),
            "application/pdf",
        ),
        "email_file": (
            uploaded_msg.name,
            uploaded_msg.getvalue(),
            "application/octet-stream",
        ),
    }

    if uploaded_prev is not None:
        files["previous_amendment_file"] = (
            uploaded_prev.name,
            uploaded_prev.getvalue(),
            "application/octet-stream",
        )

    r = HTTP.post(f"{LOCAL_API_URL}/extract", files=files, timeout=1800)
    if r.status_code != 200:
        try:
            body = r.json()
        except Exception:
            body = r.text
        return {"status": "error", "message": f"Local extract failed: {body}"}
    return r.json()


def call_local_finalize(entities: dict, lang: str, convert_to_pdf: bool = True) -> dict:
    payload = {
        "entities": entities,
        "lang": lang,
        "convert_to_pdf": convert_to_pdf,
        "return_files_base64": True,
    }

    r = HTTP.post(f"{LOCAL_API_URL}/finalize", json=payload, timeout=1800)
    if r.status_code != 200:
        try:
            body = r.json()
        except Exception:
            body = r.text
        return {"status": "error", "message": f"Local finalize failed: {body}"}
    return r.json()


def call_local_chat(question: str, chunks: list, scope=None, top_k: int = 6) -> dict:
    payload = {
        "question": question,
        "chunks": chunks,
        "scope": scope,
        "top_k": top_k,
    }

    r = HTTP.post(f"{LOCAL_API_URL}/chat", json=payload, timeout=600)
    if r.status_code != 200:
        try:
            body = r.json()
        except Exception:
            body = r.text
        return {"status": "error", "message": f"Local chat failed: {body}"}
    return r.json()


def _is_empty_value(v) -> bool:
    if v is None:
        return True
    s = str(v).strip()
    if s == "":
        return True
    if s.lower() in {"none", "null", "n/a", "-", "n.v.t."}:
        return True
    return False


def _ordered_items(d: dict, preferred: list):
    items, used = [], set()

    for key in preferred:
        if key in d:
            items.append((key, d[key]))
            used.add(key)

    for key, val in d.items():
        if key not in used:
            items.append((key, val))

    return items


def get_section_dict(out: dict, section: str) -> dict:
    if not isinstance(out, dict):
        return {}

    v = out.get(section)
    if isinstance(v, dict) and v:
        return v

    ent = out.get("entities")
    if isinstance(ent, dict):
        v = ent.get(section)
        if isinstance(v, dict) and v:
            return v

    fin = out.get("final")
    if isinstance(fin, dict):
        v = fin.get(section)
        if isinstance(v, dict) and v:
            return v

    return {}


def _is_annex_text_key(k: str) -> bool:
    kl = k.lower()
    return (
        "bijlage" in kl
        or "annex" in kl
        or "nieuw" in kl
        or "updated" in kl
        or "gewijzigd" in kl
        or "samenvatting" in kl
        or "summary" in kl
        or "wijzigingsplan" in kl
        or "changes summary" in kl
        or "wijzigingen" in kl
    )


def _ensure_state():
    defaults = {
        "stage": "upload",
        "entities": None,
        "edited": None,
        "bundle": None,
        "case_id": None,
        "lang": "nl",
        "generated_pdf": None,
        "generated_docx": None,
        "file_names": {"pdf": None, "msg": None, "previous": None},
    }

    for k, v in defaults.items():
        if k not in st.session_state:
            st.session_state[k] = v


def reset_flow():
    for k in ["stage", "entities", "edited", "bundle", "case_id", "generated_pdf", "generated_docx"]:
        st.session_state[k] = None

    st.session_state.stage = "upload"
    st.session_state.lang = "nl"
    st.session_state.file_names = {"pdf": None, "msg": None, "previous": None}


def section_header(number: int, title: str, subtitle: str = ""):
    st.markdown(
        f"""
        <div class="section-heading">
            <span class="section-number">{number}</span>
            <span class="section-title-text">{title}</span>
        </div>
        <div class="section-subtitle">{subtitle}</div>
        """,
        unsafe_allow_html=True,
    )


st.set_page_config(
    page_title="Procurement Web App",
    layout="wide",
    initial_sidebar_state="expanded",
)

st.markdown(
    """
<style>
[data-testid="stHeader"] {
    background: #FFF4EA !important;
    height: 0px !important;
    min-height: 0px !important;
}

[data-testid="stHeader"]::after {
    content: none !important;
}

html, body, .stApp {
    font-family: "Segoe UI", system-ui, -apple-system, BlinkMacSystemFont, "Roboto", sans-serif;
}

.stApp {
    background: #FFF4EA;
}

.block-container {
    width: min(92vw, 1180px);
    max-width: 1180px;
    padding-top: clamp(2rem, 4vw, 4rem);
    padding-bottom: 4rem;
}

[data-testid="stSidebar"] {
    background: #FFF4EA !important;
    border-right: 1px solid #E9D8C9;
}

[data-testid="stSidebar"][aria-expanded="true"] {
    width: 230px;
}

[data-testid="stSidebar"][aria-expanded="false"] {
    width: 230px;
    margin-left: -230px;
}

.sidebar-title {
    font-size: 13px;
    font-weight: 750;
    color: #111827;
    margin-top: 1rem;
    margin-bottom: 0.35rem;
}

.step-pill {
    display: inline-block;
    padding: 5px 11px;
    border-radius: 999px;
    font-size: 11px;
    font-weight: 700;
    margin-right: 8px;
}

.step-pill-active {
    background-color: #FF6600;
    color: #FFFFFF;
}

.step-pill-inactive {
    background-color: #F3E8DD;
    color: #4B5563;
}

div[data-testid="stVerticalBlockBorderWrapper"] {
    background: rgba(255, 255, 255, 0.78);
    border: 1px solid rgba(220, 205, 190, 0.9);
    border-radius: 16px;
    padding: clamp(18px, 2vw, 26px);
    margin: 22px 0;
    box-shadow: 0 10px 26px rgba(80, 60, 45, 0.08);
}

.case-overview {
    background: rgba(255, 255, 255, 0.72);
    border: 1px solid rgba(220, 205, 190, 0.9);
    border-radius: 16px;
    padding: clamp(18px, 2vw, 26px);
    margin: 28px 0;
    box-shadow: 0 10px 26px rgba(80, 60, 45, 0.07);
}

.case-title {
    font-size: 18px;
    font-weight: 760;
    color: #111827;
    margin-bottom: 4px;
}

.case-subtitle {
    font-size: 13px;
    color: #6B7280;
    margin-bottom: 18px;
}

.metric-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 16px;
}

.metric-card {
    background: #FFFDFB;
    border: 1px solid #E9D8C9;
    border-radius: 12px;
    padding: 16px 18px;
}

.metric-label {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: #6B7280;
    margin-bottom: 6px;
}

.metric-value {
    font-size: 15px;
    font-weight: 750;
    color: #111827;
    line-height: 1.35;
    overflow-wrap: anywhere;
}

.section-heading {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 8px;
}

.section-number {
    min-width: 34px;
    height: 34px;
    border-radius: 10px;
    background: #FF6600;
    color: #FFFFFF;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 15px;
    font-weight: 800;
    box-shadow: 0 4px 10px rgba(255, 102, 0, 0.22);
}

.section-title-text {
    font-size: clamp(18px, 2vw, 22px);
    font-weight: 780;
    color: #111827;
}

.section-subtitle {
    font-size: 13px;
    color: #6B7280;
    margin: -4px 0 16px 46px;
}

.stButton button {
    min-height: 42px;
    background: #FF6600 !important;
    color: #FFFFFF !important;
    border-radius: 8px !important;
    padding: 0.6rem 1.25rem !important;
    font-weight: 700 !important;
    border: 1px solid #FF6600 !important;
    box-shadow: 0 4px 10px rgba(255, 102, 0, 0.18);
}

.stButton button:hover {
    background: #E65C00 !important;
    border-color: #E65C00 !important;
}

div[data-testid="stExpander"] {
    background: #FFFDFB;
    border: 1px solid #E9D8C9;
    border-radius: 10px;
    box-shadow: none;
}

div[data-testid="stProgressBar"] > div > div > div {
    background-color: #FF6600 !important;
}

@media (max-width: 850px) {
    .metric-grid {
        grid-template-columns: 1fr;
    }

    .section-subtitle {
        margin-left: 0;
    }

    .section-heading {
        align-items: flex-start;
    }
}
</style>
""",
    unsafe_allow_html=True,
)

_ensure_state()

base_dir = os.path.dirname(__file__)
logo_path = os.path.join(base_dir, "assets", "logo_nn-pos-rgb.svg")

if os.path.exists(logo_path):
    st.sidebar.image(logo_path, use_column_width=True)
    st.sidebar.markdown("<br>", unsafe_allow_html=True)

st.sidebar.markdown("<div class='sidebar-title'>About Procurement AI</div>", unsafe_allow_html=True)
st.sidebar.info("AI-powered tools for contract amendments and procurement workflows.")

st.sidebar.markdown("<div class='sidebar-title'>Navigation</div>", unsafe_allow_html=True)
menu = st.sidebar.radio(
    "Select a page:",
    ["Home", "Contract Amendment Generator", "Work Order Generator (Coming Soon)"],
    label_visibility="collapsed",
)

st.sidebar.markdown("<div class='sidebar-title'>Guidelines</div>", unsafe_allow_html=True)
st.sidebar.success("Ensure uploads follow NN data privacy and security policies.")

try:
    health = HTTP.get(f"{LOCAL_API_URL}/health", timeout=5)
    st.sidebar.caption(f"Local backend: {health.status_code}")
except Exception as e:
    st.sidebar.error(f"Backend not reachable: {e}")


if menu == "Home":
    st.title("Procurement Centralized Web Application")
    st.caption("Your single access point for NN Procurement AI tools.")
    st.markdown("---")

    img_path = os.path.join(base_dir, "assets", "10.jpg")
    if os.path.exists(img_path):
        with open(img_path, "rb") as f:
            data = f.read()
        b64 = base64.b64encode(data).decode()
        st.markdown(
            f"""
            <div style="width:100%; height:440px; overflow:hidden; border-radius:12px;">
                <img src="data:image/webp;base64,{b64}"
                    style="width:100%; height:100%; object-fit:cover; object-position:right center; display:block;">
            </div>
            """,
            unsafe_allow_html=True,
        )

    st.markdown(
        """
**What you can do here**

- Generate contract amendments automatically
- Review and adjust extracted contract metadata
- Preview the generated amendment document
- Generate work orders soon
"""
    )

elif menu == "Work Order Generator (Coming Soon)":
    st.title("Work Order Generator")
    st.caption("This module is under construction.")
    st.markdown("---")
    st.info("Coming soon.")

elif menu == "Contract Amendment Generator":
    st.title("Contract Amendment Generator")
    st.caption("Step-by-step: Upload -> Extract -> Edit -> Generate -> Preview & Download")
    st.markdown("---")

    if st.session_state.stage == "upload":
        st.markdown(
            """
<span class="step-pill step-pill-active">STEP 1</span>
<span class="step-pill step-pill-inactive">STEP 2</span>
<span class="step-pill step-pill-inactive">STEP 3</span>
<strong>Upload your source files</strong>
""",
            unsafe_allow_html=True,
        )

        st.write(UI.UPLOAD_HINT)

        use_previous = st.checkbox(
            "I have a previous amendment version",
            help="If enabled, upload previous amendment + original contract + email (.msg).",
        )

        col1, col2 = st.columns(2)
        uploaded_pdf = col1.file_uploader("Contract PDF", type=["pdf"])
        uploaded_msg = col2.file_uploader("Email (.msg)", type=["msg"])

        uploaded_prev = None
        if use_previous:
            uploaded_prev = st.file_uploader("Previous Amendment (PDF/DOCX)", type=["pdf", "docx"])

        colA, colB, _ = st.columns([1, 1, 4])

        if colA.button("Extract Entities"):
            try:
                if not uploaded_pdf or not uploaded_msg:
                    fatal_user(UI.NEED_PDF_MSG)

                if use_previous and not uploaded_prev:
                    fatal_user(UI.NEED_PREV)

                status = st.empty()
                progress = st.progress(0)

                status.info("Calling local contract API...")
                progress.progress(25)

                out = call_local_extract(
                    uploaded_pdf=uploaded_pdf,
                    uploaded_msg=uploaded_msg,
                    uploaded_prev=uploaded_prev if use_previous else None,
                )

                progress.progress(100)
                status.success(UI.DONE_OK)

                if not isinstance(out, dict) or out.get("status") != "success":
                    safe_exception(RuntimeError(f"Extract failed payload: {out}"), context="local_extract")
                    st.stop()

                entities = out.get("entities")
                if not isinstance(entities, dict) or not entities:
                    entities = {k: v for k, v in out.items() if k not in {"status", "message"}}

                if not isinstance(entities, dict) or not entities:
                    safe_exception(RuntimeError(f"No entities returned. Payload: {out}"), context="extract_entities")
                    st.stop()

                st.session_state.bundle = out
                st.session_state.entities = entities
                st.session_state.edited = dict(entities)
                st.session_state.lang = out.get("_lang") or entities.get("_lang") or "nl"
                st.session_state.case_id = out.get("case_id") or "local-case"

                docx_b64 = out.get("docx_base64") or ""
                pdf_b64 = out.get("pdf_base64") or ""

                st.session_state.generated_docx = base64.b64decode(docx_b64) if docx_b64 else None
                st.session_state.generated_pdf = base64.b64decode(pdf_b64) if pdf_b64 else None

                st.session_state.stage = "review"
                st.rerun()

            except Exception as e:
                safe_exception(e, context="Extract button")

        if colB.button("Reset"):
            reset_flow()
            st.rerun()

    if st.session_state.stage == "review" and st.session_state.entities:
        entities = st.session_state.edited or st.session_state.entities
        bundle = st.session_state.bundle or {}

        contract_no = entities.get("Contractnummer") or entities.get("Contract Number") or "-"
        title_val = entities.get("Titel Overeenkomst") or entities.get("Agreement Title") or "-"
        start = entities.get("Startdatum") or entities.get("Start Date") or "?"
        end = entities.get("Einddatum") or entities.get("End Date") or "?"

        st.markdown(
            f"""
            <div class="case-overview">
                <div class="case-title">Case overview</div>
                <div class="case-subtitle">Core contract metadata extracted from the uploaded documents.</div>

                <div class="metric-grid">
                    <div class="metric-card">
                        <div class="metric-label">Contract number</div>
                        <div class="metric-value">{contract_no}</div>
                    </div>

                    <div class="metric-card">
                        <div class="metric-label">Title</div>
                        <div class="metric-value">{title_val}</div>
                    </div>

                    <div class="metric-card">
                        <div class="metric-label">Term</div>
                        <div class="metric-value">{start} -> {end}</div>
                    </div>
                </div>
            </div>
            """,
            unsafe_allow_html=True,
        )

        with st.container(border=True):
            section_header(1, "Contract overview & summary", "Key contract context prepared for review.")

            summary_label_map = {
                "Bijlage Algemene Samenvatting": "Algemene Samenvatting",
                "Bijlage Financieel Samenvatting": "Financieel Samenvatting",
                "General Annex Summary": "General Summary",
                "Schedule Finance Summary": "Finance Summary",
                "Algemene Samenvatting": "Algemene Samenvatting",
                "Financieel Samenvatting": "Financieel Samenvatting",
                "General Summary": "General Summary",
                "Financial Summary": "Finance Summary",
            }

            preferred_overview_order = list(summary_label_map.keys())

            summaries = {
                k: entities.get(k)
                for k in preferred_overview_order
                if not _is_empty_value(entities.get(k))
            }

            summary_items = _ordered_items(summaries, preferred_overview_order)

            if not summary_items:
                st.info("No contract summaries detected.")
            else:
                with st.expander("View contract summaries", expanded=False):
                    for field, text in summary_items:
                        if not _is_empty_value(text):
                            st.markdown(f"**{summary_label_map.get(field, field)}**")
                            if isinstance(text, (dict, list)):
                                st.json(text)
                            else:
                                st.write(text)
                            st.markdown("---")

        with st.container(border=True):
            section_header(2, "Requested changes from the email", "Detected amendment instructions from the source email.")

            requested_changes = get_section_dict(bundle, "requested_changes")
            if not requested_changes:
                requested_changes = {
                    k: v
                    for k, v in entities.items()
                    if "gewijzigd" in k.lower() or "changed" in k.lower()
                }

            change_label_map = {
                "Bijlage Diensten Gewijzigd": "Diensten Gewijzigd",
                "Bijlage Financieel Pricing Gewijzigd": "Financieel Pricing Gewijzigd",
                "Bijlage Financieel Implementatie Gewijzigd": "Financieel Implementatie Gewijzigd",
                "Bijlage Financieel Facturering Gewijzigd": "Financieel Facturering Gewijzigd",
                "Bijlage Financieel Indexatie Gewijzigd": "Financieel Indexatie Gewijzigd",
                "Bijlage Governance & Communicatie Gewijzigd": "Governance & Communicatie Gewijzigd",
                "Schedule Services Changed": "Services Changed",
                "Schedule Finance Pricing Changed": "Finance Pricing Changed",
                "Schedule Finance Implementation Changed": "Finance Implementation Changed",
                "Schedule Finance Billing Changed": "Finance Billing Changed",
                "Schedule Finance Indexation Changed": "Finance Indexation Changed",
                "Schedule Governance & Communication Changed": "Governance & Communication Changed",
            }

            preferred_change_order = list(change_label_map.keys()) + ["Gewijzigde Bijlagen"]
            change_items = _ordered_items(requested_changes, preferred_change_order)

            if not change_items:
                st.info("No requested changes detected in the email.")
            else:
                with st.expander("View requested email changes", expanded=False):
                    for field, text in change_items:
                        if not _is_empty_value(text):
                            st.markdown(f"**{change_label_map.get(field, field)}**")
                            if isinstance(text, (dict, list)):
                                st.json(text)
                            else:
                                st.write(text)
                            st.markdown("---")

        with st.container(border=True):
            section_header(3, "Ask a question about the documents", "Ask targeted questions using the uploaded contract and email.")

            q = st.text_input("Your question", placeholder="E.g., Did they ask about extending the contract term?")

            if st.button("Ask"):
                if not q.strip():
                    st.warning("Please enter a question.")
                else:
                    chunks = (st.session_state.bundle or {}).get("chunks", [])
                    out = call_local_chat(question=q, chunks=chunks)

                    if out.get("status") == "success":
                        st.markdown("**Answer**")
                        st.write(out.get("answer", ""))

                        citations = out.get("citations", [])
                        if citations:
                            st.markdown("**Sources**")
                            for c in citations:
                                st.write(f"- {c.get('filename')} ({c.get('doc_type')})")
                    else:
                        st.warning(out.get("message", "Chat failed."))

        with st.container(border=True):
            section_header(4, "Validate template placeholders", "Confirm values or edit them before generating the amendment.")

            confirm = st.radio(
                "Are these extracted values correct for the amendment template?",
                ["Yes - everything is correct", "No - review and edit"],
                index=1,
            )

            summaries_for_exclusion = summaries if isinstance(summaries, dict) else {}
            requested_for_exclusion = requested_changes if isinstance(requested_changes, dict) else {}
            excluded_keys = set(summaries_for_exclusion.keys()) | set(requested_for_exclusion.keys())

            core_entities = {
                k: v
                for k, v in entities.items()
                if k not in excluded_keys
                and k not in HIDDEN_KEYS
                and not k.startswith("_")
                and not _is_empty_value(v)
                and not _is_annex_text_key(k)
            }

            with st.expander("Advanced table view of editable fields", expanded=False):
                df_all = pd.DataFrame([(k, v) for k, v in core_entities.items()], columns=["Field", "Value"])
                df_edit = st.data_editor(df_all, use_container_width=True, key="core_table_editor")

                edited_core = {}
                for _, row in df_edit.iterrows():
                    field = row["Field"]
                    if field in core_entities:
                        edited_core[field] = row["Value"]

                merged = dict(entities)
                merged.update(edited_core)
                st.session_state.edited = merged
                entities = merged

            if confirm.strip().startswith("No"):
                section_header(5, "Edit selected fields", "Update only the fields that need correction.")
                all_fields = list(core_entities.keys())
                selected = st.multiselect("Select fields", options=all_fields, default=[])

                if selected:
                    with st.form("edit_form"):
                        updates = {}
                        for field in selected:
                            updates[field] = st.text_input(field, str(entities.get(field, "")))
                        if st.form_submit_button("Apply"):
                            for k, v in updates.items():
                                st.session_state.edited[k] = v
                            st.success("Updated.")
                            entities = st.session_state.edited

        with st.container(border=True):
            section_header(6, "Generate and review amendment", "Create the final Word and PDF amendment documents.")

            colA, colB = st.columns(2)

            if colA.button("Generate Amendment"):
                with st.spinner("Generating amendment via local API..."):
                    out = call_local_finalize(
                        entities=st.session_state.edited or st.session_state.entities,
                        lang=st.session_state.lang,
                        convert_to_pdf=True,
                    )

                    if not isinstance(out, dict) or out.get("status") != "success":
                        safe_exception(RuntimeError(f"Local finalize failed: {out}"), context="local_finalize")
                        st.stop()

                    docx_b64 = out.get("docx_base64") or ""
                    pdf_b64 = out.get("pdf_base64") or ""

                    st.session_state.generated_docx = base64.b64decode(docx_b64) if docx_b64 else None
                    st.session_state.generated_pdf = base64.b64decode(pdf_b64) if pdf_b64 else None

                    if st.session_state.generated_pdf:
                        user_success(UI.PDF_READY)
                    elif st.session_state.generated_docx:
                        user_warning(UI.DOCX_TO_PDF_FAILED)

            if colB.button("Start over"):
                reset_flow()
                st.rerun()

    pdf_bytes = st.session_state.get("generated_pdf")
    docx_bytes = st.session_state.get("generated_docx")

    if pdf_bytes:
        st.markdown("### Preview")
        b64 = base64.b64encode(pdf_bytes).decode("utf-8")
        st.markdown(
            f"""
            <iframe
                src="data:application/pdf;base64,{b64}"
                width="100%"
                height="900"
                style="border: 1px solid #D0D4DA; border-radius: 10px;"
            ></iframe>
            """,
            unsafe_allow_html=True,
        )

        st.download_button(
            "Download Contract Amendment (PDF)",
            data=pdf_bytes,
            file_name="contract_amendment.pdf",
            mime="application/pdf",
        )

        if docx_bytes:
            st.download_button(
                "Download Contract Amendment (Word)",
                data=docx_bytes,
                file_name="contract_amendment.docx",
                mime="application/vnd.openxmlformats-officedocument.wordprocessingml.document",
            )

    elif docx_bytes:
        user_info("PDF preview not available. Word file is ready for download.")
        st.download_button(
            "Download Contract Amendment (Word)",
            data=docx_bytes,
            file_name="contract_amendment.docx",
            mime="application/vnd.openxmlformats-officedocument.wordprocessingml.document",
        )
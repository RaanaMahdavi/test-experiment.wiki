4:43:15 Reading file: 0da6d621ef0143a396eaf480e209278e.pdf
14:43:15 Extracted text from 0da6d621ef0143a396eaf480e209278e.pdf (6426 chars)
14:43:15 Reading file: 0b3138329fde487d98af9518eb6e1907.msg
14:43:15 Extracted text from 0b3138329fde487d98af9518eb6e1907.msg (178564 chars)
14:43:15 Separated into 1 contract sections and 1 email sections.
 AzureOpenAI will use custom CA cert: /var/folders/kh/v6qd84zx4bq0836f16x1m1d40000gn/T/combined-ca-bundle-local.pem
[DEBUG email Table Patch Plan] {}
[DEBUG email Tabel Wijzigingsplan] None
[DEBUG email Budget Increase Amount] 
[DEBUG email Budgetverhoging Bedrag] None
[DEBUG email Schedule Finance Changed] 
[DEBUG email Schedule Services Changed] The strippenkaart for Ibis4SAPPM and Ibis4GBA is extended from 01-03-2025 to 01-03-2026.
[DEBUG email Bijlage Financieel Gewijzigd] None
[DEBUG email Bijlage Diensten Gewijzigd] None
[DEBUG final Table Patch Plan] {}
[DEBUG final Tabel Wijzigingsplan] None
[DEBUG final Description Clause Reference] 2
[DEBUG final Finance Clause Reference] 6
[DEBUG final Omschrijving Artikelnummer] None
[DEBUG final Financieel Artikelnummer] None
[DEBUG final Budget Increase Amount] 
[DEBUG final Budgetverhoging Bedrag] None
[DEBUG final Extension Years] 1
[DEBUG final Verlengingsjaren] None
[DEBUG final New End Date] 01-03-2027
[DEBUG final Nieuwe Einddatum] None
[DEBUG renderer lang] en
[DEBUG renderer new_lines] ['2.2. The term of the Agreement will be extended with 1 year and will therefore end on 01-03-2027.']
[DEBUG renderer Table Patch Plan] {}
[DEBUG renderer Tabel Wijzigingsplan] None
[DEBUG renderer parsed table_plan] {}
[DEBUG renderer table_patch_has_rows] False
[RENDER DEBUG] finance_clause_idx: None
[RENDER DEBUG] inline_headers: []
[RENDER DEBUG] inline_rows: []
14:43:40  Amendment document successfully saved → /var/folders/kh/v6qd84zx4bq0836f16x1m1d40000gn/T/amendment_9daefd22febc4bdd99d9c3a3c2e8a53b.docx
14:43:40 ⏱ render_amendment_template took 0.07 seconds
14:43:40 Extracted text from 0da6d621ef0143a396eaf480e209278e.pdf (6426 chars)
14:43:40 Extracted text from 0b3138329fde487d98af9518eb6e1907.msg (178564 chars) THIS IS GENERATOR from pathlib import Path
from typing import Dict, Optional, List
import json
from .file_reader import combine_files_text
from .template_renderer import render_amendment_template
from .message_handler import MessageCatalog, handle_error, handle_message

class ContractAmendmentGenerator:
    """
    Handles:
    - contract baseline mode
    - previous-amendment baseline mode
    - email-only updates
    """

    def __init__(
        self,
        file_paths: List[str | Path],
        template_path: str | Path,
        output_path: str | Path,
    ):
        self.file_paths = [Path(f) for f in file_paths]
        self.template_path = Path(template_path)
        self.output_path = Path(output_path)

    # -------------------------------------------------------
    def extract_combined_text(self) -> str:
        try:
            handle_message(
                MessageCatalog.START_PROCESS.format(count=len(self.file_paths)),
                style="cyan",
            )
            text = combine_files_text(self.file_paths)
            handle_message(
                f"Combined text length: {len(text)} characters",
                style="cyan",
            )
            return text
        except Exception as e:
            handle_error(MessageCatalog.FILE_READ_ERROR.format(e), e)
            return ""

    # -------------------------------------------------------
    def run(self, validated_data: Optional[Dict[str, str]] = None) -> None:
        self._validate_paths()

        try:
            if validated_data is None:
                validated_data = {}
            # Language detection
            validated_data["_lang"] = validated_data.get("_lang") or ("en" if "amendment_en" in str(self.template_path).lower() else "nl")
            # Mode propagation
            validated_data["_mode"] = validated_data.get("_mode", "contract")
            # ---------------------------------------------------
            # TEMPLATE-SAFE PAYLOAD (ONLY STR → STR)
            # ---------------------------------------------------
            clean_payload: Dict[str, str] = {}
            PLAN_KEYS = {"Change Plan", "Wijzigingsplan"}

            for k, v in validated_data.items():
                if not isinstance(k, str):
                    continue
                if isinstance(v, str):
                    clean_payload[k] = v
                    continue
                # keep plan dict/list as JSON text so it survives into renderer/logging
                if k in PLAN_KEYS and isinstance(v, (dict, list)):
                    clean_payload[k] = json.dumps(v, ensure_ascii=False)
                    continue

                clean_payload[k] = ""
            # ---------------------------------------------------
            # Render amendment document
            # ---------------------------------------------------
            render_amendment_template(
                template_path=self.template_path,
                output_path=self.output_path,
                info=clean_payload,
            )

            handle_message(
                MessageCatalog.COMPLETED.format(path=self.output_path),
                style="green",
            )

        except Exception as e:
            handle_error(MessageCatalog.TEMPLATE_RENDER_ERROR.format(e), e)

    def _validate_paths(self) -> None:
        for f in self.file_paths + [self.template_path]:
            if not f.exists():
                raise FileNotFoundError(
                    MessageCatalog.FILE_NOT_FOUND.format(f)
                )

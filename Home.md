        def _force_table_patch_to_original_location(table_plan: dict, original_hint: dict, lang: str) -> dict:
            if not isinstance(table_plan, dict) or not table_plan:
                return table_plan
            if not isinstance(original_hint, dict) or not original_hint.get("headers"):
                return table_plan

            forced = dict(table_plan)
            original_headers = original_hint.get("headers") or []

            if lang == "en":
                forced["target_clause"] = forced.get("target_clause") or original_hint.get("target_clause") or ""
                forced["target_section"] = forced.get("target_section") or original_hint.get("target_section") or ""
                forced["table_type"] = "original_shape"
            else:
                forced["doel_artikel"] = forced.get("doel_artikel") or original_hint.get("target_clause") or ""
                forced["doel_sectie"] = forced.get("doel_sectie") or original_hint.get("target_section") or ""
                forced["tabel_type"] = "originele_vorm"

            forced["headers"] = original_headers
            return forced

        def _clean_additional_table_plans(raw, lang: str) -> list[dict]:
            if isinstance(raw, str) and raw.strip().startswith("["):
                try:
                    raw = json.loads(raw)
                except Exception:
                    raw = []

            if not isinstance(raw, list):
                return []

            cleaned = []
            seen = set()

            for plan in raw:
                if not isinstance(plan, dict):
                    continue

                flag = plan.get("has_table_change") if lang == "en" else plan.get("heeft_tabelwijziging")
                table_type = str(plan.get("table_type") or plan.get("tabel_type") or "").lower()
                headers = plan.get("headers") or []
                rows = plan.get("rows") or []
                intro = plan.get("intro_clause") or ""

                if str(flag).lower() not in {"yes", "ja"}:
                    continue
                if table_type in {"reference_only", "referentie", "reference"}:
                    continue
                if not headers or not rows:
                    continue

                sig = (
                    re.sub(r"\s+", " ", intro.strip().lower()),
                    tuple(str(h).strip().lower() for h in headers),
                )
                if sig in seen:
                    continue

                seen.add(sig)
                cleaned.append(plan)

            return cleaned

        original_table_context = _extract_original_table_context(contract_text)
        original_table_hint = _extract_original_table_hint(original_table_context)
        email_text_for_llm = _compact_email_for_llm(email_text, contract_number_for_email)

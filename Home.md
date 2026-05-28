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
        delivery_desc = _clean_delivery_desc(
        data.get("Delivery Description Short")
        or data.get("Delivery Description")
        or ""
        )
        mapping["<<DELIVERY_DESC>>"] = delivery_desc
        mapping["<< XXX_DELIVERY>>"] = delivery_desc
    else:
        delivery_desc = _clean_delivery_desc(
        data.get("Omschrijving Levering Kort")
        or data.get("Omschrijving Levering")
        or ""
        )
        mapping["<<XXX_DELIVERY>>"] = delivery_desc
        mapping["<< XXX_DELIVERY>>"] = delivery_desc

    
    mapping["<<SIGNER_NN_1>>"] = (data.get("Signer NN 1") or "").strip()
    mapping["<< SIGNER_NN_1>>"] = mapping["<<SIGNER_NN_1>>"]
    mapping["<<SIGNER_NN_2>>"] = (data.get("Signer NN 2") or "").strip()
    mapping["<< SIGNER_NN_2>>"] = mapping["<<SIGNER_NN_2>>"]

    return mapping
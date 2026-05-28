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
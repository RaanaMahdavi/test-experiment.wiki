Change only this block:

```python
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
```

to this:

```python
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
```

And you can remove `_clean_delivery_desc` if you only used it here.
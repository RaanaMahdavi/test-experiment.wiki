In `_build_placeholder_mapping()`, change this:

```python
mapping["<<DELIVERY_DESC>>"] = data.get("Delivery Description", "")
mapping["<< XXX_DELIVERY>>"] = data.get("Delivery Description", "")
```

to this:

```python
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
```

This makes `Delivery Description = "delivery of cookie scans and tooling"` become just:

```text
cookie scans and tooling
```

so the template sentence `for the delivery of <<DELIVERY_DESC>>` renders correctly.
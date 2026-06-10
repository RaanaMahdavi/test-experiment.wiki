import pandas as pd

paths = {
    "invoice": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025.xlsx",
    "po": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Purchase orders.xlsx",
    "contract": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/proactis_contract_2025",
    "taxonomy": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/Procurement_Taxonomy_Cleaned_2.xlsx",
    "annotated": "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/annotated.xlsx",
}

print("Testing Spark reads...")
for name, path in paths.items():
    try:
        if name == "contract":
            n = spark.read.parquet(path).count()
        else:
            n = spark.read.format("excel").option("headerRows", 1).load(path).count()
        print(f"OK Spark {name}: {n} rows")
    except Exception as e:
        print(f"FAILED Spark {name}: {str(e)[:300]}")

print("\nTesting pandas read for annotated.xlsx...")
try:
    annotated_pdf = pd.read_excel(paths["annotated"], header=0, engine="openpyxl")
    annotated_pdf.columns = [str(c).strip() for c in annotated_pdf.columns]
    print("OK pandas annotated rows:", len(annotated_pdf))
    print("Columns:", annotated_pdf.columns.tolist())
    display(annotated_pdf.head(20))
except Exception as e:
    print("FAILED pandas annotated:", str(e)[:500])
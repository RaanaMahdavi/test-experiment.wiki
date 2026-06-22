import os
import shutil
import pandas as pd

PARQUET_PATH = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_taxonomy_ensemble_reclassified_v5"
OUT_DIR = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/report"
OUT_XLSX = f"{OUT_DIR}/spend_2025_taxonomy_ensemble_reclassified_v5.xlsx"
LOCAL_XLSX = "/tmp/spend_2025_taxonomy_ensemble_reclassified_v5.xlsx"

os.makedirs(OUT_DIR, exist_ok=True)

print("Reading parquet...")
sdf = spark.read.parquet(PARQUET_PATH)

print("Rows:", sdf.count())
print("Columns:", len(sdf.columns))

# Optional: stable ordering if row_id exists
if "row_id" in sdf.columns:
    sdf = sdf.orderBy("row_id")

print("Converting to pandas...")
pdf = sdf.toPandas()

print("Writing Excel locally...")
pdf.to_excel(LOCAL_XLSX, index=False, engine="openpyxl")

print("Copying Excel to Volume...")
shutil.copy2(LOCAL_XLSX, OUT_XLSX)

print("Saved Excel:")
print(OUT_XLSX)
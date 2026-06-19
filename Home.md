






    accuracy                           0.93       396
   macro avg       0.85      0.88      0.84       396
weighted avg       0.95      0.93      0.94       396

Loaded cached embeddings: /local_disk0/tmp/procurement_taxonomy_ensemble_v5/taxonomy_embeddings_v5.npz
Model saved: /Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/model/procurement_taxonomy_ensemble_v5/procurement_taxonomy_ensemble_v5.pkl
Loading and enriching spend to classify...
invoice rows before filter: 113358
invoice rows after Supplier Number ^3000 filter: 60578
po rows: 703
contract rows: 38048
/databricks/spark/python/pyspark/sql/connect/expressions.py:1134: UserWarning: WARN WindowExpression: No Partition Defined for Window operation! Moving all data to a single partition, this can cause serious performance degradation.
  warnings.warn(
Rows to classify: 60578
Predicting rows 1-500
......




Resting 15s after 16400 LLM calls...
Saved chunk to: /Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_taxonomy_ensemble_reclassified_v5
Predicting rows 46501-47000


Saved chunk to: /Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/spend_2025_taxonomy_ensemble_reclassified_v5
Predicting rows 47001-47500


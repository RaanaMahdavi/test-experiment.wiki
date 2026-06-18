Testing Azure OpenAI embeddings...
Embedding dimensions: 3072
Taxonomy final codes including 207.1: 94
Annotated read with pandas: 10804 rows
Annotated rows: 10804
Feedback source distribution:
correction_source
unresolved_annotation                    8817
accepted_previous_model                  1066
expert_corrected_code_in_model_column     917
incorrect_without_parseable_code            4
Name: count, dtype: int64
Corrected label distribution, top 30:
corrected_final_code
         8821
504.1     358
306.1     274
602.4     269
207.1     178
301.1     152
101.2     133
603.3      89
606.1      88
103.2      58
202.1      56
305.1      48
502.1      33
201.1      31
404.2      29
503.1      27
501.1      23
102.1      16
701.1      14
702.1      13
705.1      12
605.4      12
105.1      11
104.1      11
411.3       8
405.1       6
607.2       6
204.1       5
299.1       4
604.4       3
Name: count, dtype: int64
Training rows after filtering: 1977
Unresolved/rare review rows: 8827
Training classes: 33
Review rows written: /Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/model/procurement_taxonomy_ensemble_v5_review_rows

/databricks/python/lib/python3.12/site-packages/sklearn/linear_model/_sag.py:348: ConvergenceWarning: The max_iter was reached which means the coef_ did not converge
  warnings.warn(
Holdout accuracy: 0.9192
Holdout macro F1: 0.8165
              precision    recall  f1-score   support

       101.2       0.89      0.89      0.89        27
       102.1       0.75      1.00      0.86         3
       103.2       1.00      1.00      1.00        12
       104.1       1.00      0.50      0.67         2
       105.1       0.33      0.50      0.40         2
       201.1       1.00      0.83      0.91         6
       202.1       1.00      0.91      0.95        11
       204.1       1.00      1.00      1.00         1
       207.1       0.92      1.00      0.96        36
       299.1       1.00      1.00      1.00         1
       301.1       1.00      1.00      1.00        30
       305.1       1.00      1.00      1.00        10
       306.1       1.00      0.96      0.98        55
       402.1       0.00      0.00      0.00         0
       404.2       0.00      0.00      0.00         6
       405.1       1.00      1.00      1.00         1
       411.3       0.20      1.00      0.33         2
       501.1       1.00      1.00      1.00         5
       502.1       1.00      1.00      1.00         7
       503.1       1.00      1.00      1.00         5
       504.1       0.99      1.00      0.99        72
       602.4       1.00      0.85      0.92        54
       603.3       0.72      0.72      0.72        18
       605.4       1.00      0.50      0.67         2
       606.1       0.89      0.94      0.92        18
       607.2       1.00      1.00      1.00         1
       701.1       0.75      1.00      0.86         3
       702.1       1.00      0.67      0.80         3
       705.1       1.00      0.50      0.67         2
       901.1       1.00      1.00      1.00         1

    accuracy                           0.92       396
   macro avg       0.85      0.83      0.82       396
weighted avg       0.94      0.92      0.92       396


•••
Go to

Migrate your traces to Unity Catalog for unlimited storage, fine-grained access controls, and queryability from notebooks, SQL, and dashboards.


MLflow Trace UI
[Learn More](https://mlflow.org/docs/latest/llms/tracing/index.html)


ExecutionError: (org.apache.spark.SparkSecurityException) [INSUFFICIENT_PERMISSIONS] Insufficient privileges:
User does not have permission SELECT on any file. SQLSTATE: 42501

JVM stacktrace:
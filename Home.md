sdf:pyspark.sql.connect.dataframe.DataFrame
status:string
n:long
test_sdf:pyspark.sql.connect.dataframe.DataFrame
status:string
n:long
1. Disabling MLflow autologging...
mlflow.openai disable note: No package metadata was found for openai
OK MLflow autologging disabled

2. Testing direct Python write to /Volumes...
OK direct pickle write: /Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/model/permission_test_v5/test_pickle.pkl

3. Testing direct Python read from /Volumes...
OK direct pickle read: {'message': 'permission test', 'array': array([1, 2, 3])}

4. Testing Spark write to output-like parquet path...
OK Spark parquet write: /Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/model/permission_test_v5/test_parquet

5. Testing Spark read from that parquet path...
OK Spark parquet read count: 2

Table


2 rows
|
45.469s runtime
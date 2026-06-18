import os
import pickle
import tempfile
import numpy as np

print("1. Disabling MLflow autologging...")
try:
    import mlflow
    mlflow.autolog(disable=True)
    try:
        mlflow.sklearn.autolog(disable=True)
    except Exception as e:
        print("mlflow.sklearn disable note:", str(e)[:200])
    try:
        mlflow.openai.autolog(disable=True)
    except Exception as e:
        print("mlflow.openai disable note:", str(e)[:200])
    print("OK MLflow autologging disabled")
except Exception as e:
    print("MLflow not available or disable failed:", str(e)[:300])

MODEL_DIR_TEST = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/model/permission_test_v5"
MODEL_FILE_TEST = f"{MODEL_DIR_TEST}/test_pickle.pkl"

print("\n2. Testing direct Python write to /Volumes...")
try:
    os.makedirs(MODEL_DIR_TEST, exist_ok=True)
    test_obj = {
        "message": "permission test",
        "array": np.array([1, 2, 3]),
    }
    with open(MODEL_FILE_TEST, "wb") as f:
        pickle.dump(test_obj, f)
    print("OK direct pickle write:", MODEL_FILE_TEST)
except Exception as e:
    print("FAILED direct pickle write:")
    print(type(e).__name__, str(e)[:1000])

print("\n3. Testing direct Python read from /Volumes...")
try:
    with open(MODEL_FILE_TEST, "rb") as f:
        loaded = pickle.load(f)
    print("OK direct pickle read:", loaded)
except Exception as e:
    print("FAILED direct pickle read:")
    print(type(e).__name__, str(e)[:1000])

print("\n4. Testing Spark write to output-like parquet path...")
TEST_PARQUET = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/model/permission_test_v5/test_parquet"
try:
    test_sdf = spark.createDataFrame(
        [("ok", 1), ("ok", 2)],
        ["status", "n"]
    )
    test_sdf.write.mode("overwrite").parquet(TEST_PARQUET)
    print("OK Spark parquet write:", TEST_PARQUET)
except Exception as e:
    print("FAILED Spark parquet write:")
    print(type(e).__name__, str(e)[:1000])

print("\n5. Testing Spark read from that parquet path...")
try:
    sdf = spark.read.parquet(TEST_PARQUET)
    print("OK Spark parquet read count:", sdf.count())
    display(sdf)
except Exception as e:
    print("FAILED Spark parquet read:")
    print(type(e).__name__, str(e)[:1000])

print("\nPermission test finished.")
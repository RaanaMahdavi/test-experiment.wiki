Change exactly these parts.

**Change 1: Replace The First MLflow Block**

Find this near the imports:

```python
# Disable Databricks / MLflow automatic model and trace logging. On some
# Unity Catalog clusters, autologging can trigger ANY FILE permission errors.
try:
    import mlflow
    mlflow.autolog(disable=True)
    try:
        mlflow.sklearn.autolog(disable=True)
    except Exception:
        pass
    try:
        mlflow.openai.autolog(disable=True)
    except Exception:
        pass
except Exception:
    pass
```

Replace it with this:

```python
# Hard-disable Databricks / MLflow automatic model and trace logging.
os.environ["MLFLOW_AUTOLOGGING_ENABLED"] = "false"
os.environ["DATABRICKS_MLFLOW_TRACING_ENABLED"] = "false"
os.environ["MLFLOW_ENABLE_TRACING"] = "false"

try:
    import mlflow

    while mlflow.active_run() is not None:
        mlflow.end_run()

    mlflow.autolog(disable=True, exclusive=True, silent=True)

    try:
        import mlflow.sklearn
        mlflow.sklearn.autolog(disable=True, silent=True)
    except Exception:
        pass

    try:
        import mlflow.openai
        mlflow.openai.autolog(disable=True, silent=True)
    except Exception:
        pass

    print("MLflow/autologging disabled.")
except Exception as e:
    print("MLflow disable note:", str(e)[:300])
```

**Change 2: Delete The Bottom Duplicate Safety Block**

At the bottom, delete everything from this line:

```python
# ============================================================
# FINAL SAFETY FIXES - paste before main(...)
# ============================================================
```

down to this comment:

```python
# Run both training and inference.
```

So delete this whole section:

```python
# ============================================================
# FINAL SAFETY FIXES - paste before main(...)
# ============================================================

# 1. Hard-disable MLflow / Databricks autologging and tracing
import os

os.environ["MLFLOW_AUTOLOGGING_ENABLED"] = "false"
os.environ["DATABRICKS_MLFLOW_TRACING_ENABLED"] = "false"
os.environ["MLFLOW_ENABLE_TRACING"] = "false"

try:
    import mlflow
    while mlflow.active_run() is not None:
        mlflow.end_run()

    mlflow.autolog(disable=True, exclusive=True, silent=True)

    try:
        import mlflow.sklearn
        mlflow.sklearn.autolog(disable=True, silent=True)
    except Exception:
        pass

    try:
        import mlflow.openai
        mlflow.openai.autolog(disable=True, silent=True)
    except Exception:
        pass

    print("MLflow/autologging disabled.")
except Exception as e:
    print("MLflow disable note:", str(e)[:300])


# 2. Safe model save/load paths
def save_model_artifact(artifact: Dict[str, Any]) -> None:
    model_file = f"{MODEL_DIR}/procurement_taxonomy_ensemble_v5.pkl"
    os.makedirs(MODEL_DIR, exist_ok=True)

    with open(model_file, "wb") as f:
        pickle.dump(artifact, f)

    print("Model saved:", model_file)


def load_model() -> Dict[str, Any]:
    model_file = f"{MODEL_DIR}/procurement_taxonomy_ensemble_v5.pkl"

    with open(model_file, "rb") as f:
        return pickle.load(f)


# 3. Replace ONLY the bad save part inside train_model()
# In your train_model(), DELETE these old lines:
#
# local_model = "/tmp/procurement_taxonomy_ensemble_v5.pkl"
# with open(local_model, "wb") as f:
#     pickle.dump(artifact, f)
# dbutils.fs.cp(f"file:{local_model}", f"{MODEL_DIR}/procurement_taxonomy_ensemble_v5.pkl", True)
# print("Model saved:", f"{MODEL_DIR}/procurement_taxonomy_ensemble_v5.pkl")
# return artifact
#
# Replace them with:
#
# save_model_artifact(artifact)
# return artifact
```

After deletion, the bottom should look only like this:

```python
# Run both training and inference.
main(train=True, infer=True)
```

**Change 3: Confirm `train_model()` Save Part**

This part is already correct in your code. Keep it:

```python
model_file = f"{MODEL_DIR}/procurement_taxonomy_ensemble_v5.pkl"
with open(model_file, "wb") as f:
    pickle.dump(artifact, f)
print("Model saved:", model_file)
return artifact
```

**Change 4: Confirm `load_model()`**

Keep this:

```python
def load_model() -> Dict[str, Any]:
    model_file = f"{MODEL_DIR}/procurement_taxonomy_ensemble_v5.pkl"
    with open(model_file, "rb") as f:
        return pickle.load(f)
```

Then run with:

```python
MAX_ROWS = 10
main(train=True, infer=True)
```
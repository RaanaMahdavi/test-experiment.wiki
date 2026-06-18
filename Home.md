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
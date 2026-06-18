# HARD disable MLflow / Databricks autologging and tracing BEFORE training

import os

os.environ["MLFLOW_AUTOLOGGING_ENABLED"] = "false"
os.environ["DATABRICKS_MLFLOW_TRACING_ENABLED"] = "false"
os.environ["MLFLOW_ENABLE_TRACING"] = "false"

try:
    import mlflow

    # End any active MLflow run
    while mlflow.active_run() is not None:
        mlflow.end_run()

    # Disable all autologging
    mlflow.autolog(disable=True, exclusive=True, silent=True)

    try:
        import mlflow.sklearn
        mlflow.sklearn.autolog(disable=True, silent=True)
    except Exception as e:
        print("sklearn autolog disable note:", str(e)[:200])

    try:
        import mlflow.openai
        mlflow.openai.autolog(disable=True, silent=True)
    except Exception as e:
        print("openai autolog disable note:", str(e)[:200])

    print("MLflow hard-disable completed.")

except Exception as e:
    print("MLflow disable failed or unavailable:", str(e)[:500])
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
# Safety test before full run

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

import os
import pickle
import numpy as np
from sklearn.linear_model import LogisticRegression

MODEL_DIR = "/Volumes/gfmgroupitdatalabprd/procurement_spend_categorization/spend_volume/model/procurement_taxonomy_ensemble_v5"
MODEL_FILE = f"{MODEL_DIR}/small_sklearn_save_test.pkl"

print("Training tiny sklearn model...")
X = np.random.rand(50, 10)
y = np.random.choice(["504.1", "207.1"], size=50)

clf = LogisticRegression(max_iter=200)
clf.fit(X, y)

print("Saving tiny sklearn model directly to Volume...")
os.makedirs(MODEL_DIR, exist_ok=True)

with open(MODEL_FILE, "wb") as f:
    pickle.dump({"clf": clf, "test": "ok"}, f)

print("Reading tiny sklearn model back...")
with open(MODEL_FILE, "rb") as f:
    obj = pickle.load(f)

print("OK sklearn train/save/read test passed:", obj["test"])
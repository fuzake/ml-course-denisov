# Module 3 — Customer Churn: Ансамблевые методы

**Автор:** Денисов Михаил Евгеньевич, АСОиУбз-23-1  
**Дата:** 06.12.2026

## Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC |
|--------|----------|-----------|--------|-----|---------|
| Random Forest | 0.7736 | 0.5597 | 0.6898 | 0.6180 | 0.8394 |
| XGBoost | 0.7559 | 0.5311 | 0.6845 | 0.5981 | 0.8252 |
| LightGBM | 0.7622 | 0.5367 | 0.7620 | 0.6298 | 0.8368 |
| CatBoost | 0.7615 | 0.5357 | 0.7620 | 0.6291 | 0.8393 |
| **LightGBM (Optuna)** | — | — | — | — | **0.8466** |

**Лучшая модель:** LightGBM (Optuna), ROC-AUC = 0.8466 (прирост +1% к baseline).

## Быстрый старт

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://github.com/fuzake/ml-course-denisov/raw/refs/heads/main/module-3-churn"

model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
features = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
metrics = requests.get(f"{BASE_URL}/models/metrics.json").json()

print(f"ROC-AUC Optuna LightGBM: {metrics['best_roc_auc_test']:.4f}")
```

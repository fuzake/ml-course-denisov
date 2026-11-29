# Module 1 — Titanic: EDA + бинарная классификация

**Автор:** Денисов Михаил Евгеньевич, АСОиУбз-23-1  
**Дата:** 29.11.2026
## Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC |
|--------|----------|-----------|--------|-----|---------|
| Logistic Regression | 0.8045 | 0.7833 | 0.6812 | 0.7287 | 0.8486 |
| Decision Tree | 0.7821 | 0.7419 | 0.6667 | 0.7023 | 0.8132 |

**Лучшая модель:** Logistic Regression, ROC-AUC = 0.8486.

**Время обучения:** LR — 0.0029 сек, DT — 0.0024 сек.

## Быстрый старт

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://github.com/fuzake/ml-course-denisov/raw/refs/heads/main/module-1-titanic/"

model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/lr_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
features = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
metrics = requests.get(f"{BASE_URL}/models/metrics.json").json()

print(f"ROC-AUC Logistic Regression: {metrics['logistic_regression']['roc_auc']:.4f}")
```


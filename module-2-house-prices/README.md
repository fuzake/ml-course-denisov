# 🏠 Module 2 — House Prices: предобработка и регрессия

**Автор:** Денисов Михаил Евгеньевич, АСОиУбз-23-1  
**Дата:** 05.12.2026

## 📊 Результаты

| Модель | RMSE (log) | MAE (log) | R² | RMSE ($) |
|--------|-----------|-----------|-----|---------|
| Linear Regression | ~0.13 | ~0.09| ~0.9 | ~$22,246 |
| Ridge | ~0.13 | ~0.09 | ~0.90 | ~$21,919 |
| Lasso | ~0.13 | ~0.09 | ~0.91 | ~$21,278 |
| ElasticNet | ~0.13 | ~0.09 | ~0.90 | ~$21,280 |
**Лучшая модель:** Lasso, R² = 0.9066, RMSE = $21 278.

**Время обучения:** LR — 0.044 сек, Ridge — 0.012 сек, Lasso — 0.196 сек, ElasticNet — 0.117 сек.

## Быстрый старт

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://github.com/fuzake/ml-course-denisov/raw/refs/heads/main/module-2-house-prices"

model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
features = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
metrics = requests.get(f"{BASE_URL}/models/metrics.json").json()

print(f"R² Lasso: {metrics['lasso']['r2_log']:.4f}")
```

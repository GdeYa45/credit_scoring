# Credit Scoring Service

Учебный ML-сервис кредитного скоринга с разделением обучения и инференса в Docker Compose.

## Архитектура
- **`train.py`** (`dockerfile.train`) — загружает `data/scoring.csv` через `pandas`, обучает `LogisticRegression(class_weight="balanced")` из `scikit-learn` и сохраняет модель в общий volume (`/model/model.pkl`).
- **`service.py`** (`dockerfile`) — REST API на `FastAPI` + `Pydantic` (`POST /score`), запускается после завершения обучения и возвращает решение по заявке.
- **`app.py`** — веб-интерфейс заявки на `Streamlit`, отправляющий запросы в API.

## Стек
Python, Pandas, scikit-learn, joblib, FastAPI, Pydantic, Streamlit, Docker, Docker Compose.

## Запуск
1. Поднять обучение модели и API:
```bash
docker compose up --build
```
2. Запустить интерфейс Streamlit (локально):
```bash
streamlit run app.py
```

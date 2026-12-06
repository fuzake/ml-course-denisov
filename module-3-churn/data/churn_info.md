# Датасет «Telco Customer Churn» — описание

## Источник

Датасет взят с платформы Kaggle: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## Файлы

telco_churn.csv содержит 7043 строки и 21 столбец, включая целевую переменную Churn.

## Тип задачи

Бинарная классификация. Целевая переменная Churn — ушёл ли клиент (Yes / No).

## Распределение классов

No (остался): 5174 клиентов (73.5%).
Yes (ушёл): 1869 клиентов (26.5%).
Умеренный дисбаланс классов 73.5 / 26.5.

## Описание столбцов

customerID — object, уникальный ID клиента.
gender — object, пол (Female / Male).
SeniorCitizen — int (0/1), пенсионер (1 = да, 0 = нет).
Partner — object, есть ли партнёр (Yes / No).
Dependents — object, есть ли иждивенцы (Yes / No).
tenure — int, число месяцев с компанией (от 0 до 72).
PhoneService — object, подключена ли телефонная связь (Yes / No).
MultipleLines — object, несколько линий (Yes / No / No phone service).
InternetService — object, тип интернета (DSL / Fiber optic / No).
OnlineSecurity — object, онлайн-безопасность (Yes / No / No internet service).
OnlineBackup — object, онлайн-бэкап (Yes / No / No internet service).
DeviceProtection — object, защита устройства (Yes / No / No internet service).
TechSupport — object, техподдержка (Yes / No / No internet service).
StreamingTV — object, стриминговое ТВ (Yes / No / No internet service).
StreamingMovies — object, стриминговые фильмы (Yes / No / No internet service).
Contract — object, тип контракта (Month-to-month / One year / Two year).
PaperlessBilling — object, безбумажный биллинг (Yes / No).
PaymentMethod — object, способ оплаты (Electronic check / Mailed check / Bank transfer / Credit card).
MonthlyCharges — float, ежемесячная плата в долларах.
TotalCharges — object (число с пропусками), общая сумма платежей.
Churn — object, целевая: ушёл ли клиент (Yes / No).

## Особенности

TotalCharges хранится как строка, содержит ~0.2% пустых значений — преобразуется в float через pd.to_numeric(errors='coerce'), пропуски заполняются медианой.
tenure = 0 у 11 клиентов — только что подключившиеся, оставляем.
Сильный предиктор оттока: Contract (месячный), tenure (короткий), InternetService (Fiber optic).

## Структура признаков

Демографические: gender, SeniorCitizen, Partner, Dependents (4).
Услуги: PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies (9).
Аккаунт: tenure, Contract, PaperlessBilling, PaymentMethod, MonthlyCharges, TotalCharges (6).
Целевая: Churn (1).
Идентификатор: customerID (исключается).

Welcome to the ChemSolutions-AI-QC wiki!


Разбор и Объяснение каждого Контура и механизма его работы:


1)Контур А
● Цель механизма A (одной фразой)

Предсказать чистоту / годность партии заранее — ещё во время синтеза, чтобы избежать бракованных партий и дать оператору конкретную корректировку процесса.


---

● Что реально выдаёт механизм A

● Прогноз: вероятн. того, что партия будет «годной» (binary) и/или предсказанное значение чистоты (%) (regression).
● Интервал/неопределённость (confidence): насколько мы уверены в прогнозе.
● Actionable hint: простое рекомендованное изменение параметра (напр., снизить feed A на X% в Y минут) — на основании explainability / локальных контрфактов.


---

● Какие данные нужны (и как их собрать)

● Process / SCADA (онлайн): T(°C), pH, P(бар), скорость мешалки, flow rates, крутящий момент, скорость дозирования, мощность нагрева/охлаждения — частота: 1–60 s (в реальном мире — 1–10 s).
● LIMS (off-line): HPLC/GC/NMR результаты → чистота %, профиль примесей (target).
● Batch metadata (MES): рецепт ID, лот сырья, оператор, дата/время старта, этапы процесса.
● Raw material attributes: поставщик, чистота прекурсора, влажность, размер частиц.
● Lab QC timestamps → нужна привязка «время процесса → конечный результат».


---

● Preprocessing / привязка данных (most critical)

● Синхронизация тайм-серий: привязка online сигналов к batch ID (time windows: от начала партии до момента квантования).
● Windowing: для каждого партии формируем признаки по шагам (preheat, react, workup, crystallization).
● Агрегация фич: mean/std/median/min/max/last/derivative/percentile, time-in-state (сколько времени в заданном диапазоне), slope, area under curve.
● Работа со спектрами (NIR/Raman): преобразования — нормализация, baseline correction, PCA или 1D-CNN.
● Обработка пропусков: forward/backward fill с фичами “missing_ratio”, правила качества данных (Great Expectations).
● Категории: one-hot рецептов, supplier IDs (encodings), batch size.


---

● Фичи (конкретно — примеры)

● стат: temp_mean, temp_std, temp_last, temp_slope;
● pH_mean, pH_std, %time_pH_out_of_range;
● dosing_rate_mean, dosing_rate_var;
● torque_peak, torque_time_above_threshold;
● spectrum_pca1..pca10 или cnn_features;
● supplier_onehot_X;
● operator_id_onehot;
● prev_batch_quality (рендотаж/автареференс).


---

● Модели — что и почему (рекомендация)

● Базовый и быстрый прототип: XGBoost / LightGBM (classification/regression) — хорошо работает на табличных признаках, interpretable via SHAP.
● Для спектров: 1D-CNN (PyTorch) или PLS / PLS-DA (хемометрика) — если NIR/Raman есть.
● Для временных зависимостей (long process dynamics): LSTM / Temporal CNN или feature-engineering + XGBoost.
● Для доверительных интервалов: Quantile regression (Gradient Boosting Quantile) или Conformal Prediction.
● Практическая схема: ensemble из XGBoost (табличные фичи) + 1D-CNN (спектры) → объединение (stacking).


---

● Обучение и валидация — важные вещи

● Split: time-aware split (train on older batches, validate on later batches). Не делать random split, чтобы избежать утечки.
● CV: rolling time windows / blocked time series CV.
● Метрики:

classification: ROC-AUC, Precision@K (например precision for top 10% risky batches), Recall (catch OOS), F1, PR-AUC.

regression: MAE (чистота, %), RMSE, R².

calibration: Brier score (для probabilistic output).
● Business metrics to track in dev: reduction in predicted OOS → expected cost saving = (#batches * cost_per_batch * reduction%).
● Early warning evaluation: time-to-failure lead time (how early before final test model flags batch risky).



---

● Explainability & actionable recommendations

● Use SHAP (global + local) to show, какие фичи повлияли на прогноз.
● Для action suggestion: derive local partial dependence / counterfactual — test in simulation: “if dosing_rate reduced by 3% for 12 min, predicted purity increases by X%” — compute using the surrogate model (lightweight local search or linear surrogate).
● Provide recommended magnitude range (e.g., ± (2–5)%) and constraints (safety limits).
● Store explanation trail (for GxP audit): why совет дали, feature values, SHAP contribution.


---

● Thresholds, alarms, UI behaviour

● Probability threshold levels:

Green: P(good) > 0.95 — continue;

Yellow: 0.8 < P(good) ≤ 0.95 — monitor + suggested minor correction;

Red: P(good) ≤ 0.8 — immediate action by operator (or require engineering review).
● For ambiguous low-confidence cases show uncertainty interval and recommend sampling for rapid inline analysis (FTIR/NIR).
● UI: «tile» predicts purity ± CI, risk meter, top-3 contributing features, recommended parameter adjustment (one line), log button (operator accepts/rejects action).



---

● Deployment (production sketch)

● Inference: streaming via Kafka → scoring service (FastAPI + Docker).
● Model registry: MLflow (model versioning, artifacts, SHAP explainer).
● Monitoring: Prometheus + Grafana for latency, predictions distribution, data drift.
● Data quality: Great Expectations on incoming streams.
● Shadow mode / canary: 2–4 weeks in shadow — system predicts, operators don’t act; compare predicted vs final QC. Then A/B testing.


---

● KPI и связь с критериями хакатона


● Критерий 1 — Актуальность/постановка (0–5):

Что показываем: реальная боль (OOS партии), числовые оценки потерь, демонстрация, что модель предсказывает OOS заранее. → High score, т.к. вы решаете критическую проблему.


● Критерий 2 — Инновации (0–5):

Что показываем: 1D-CNN на спектрах + PLS + Bayesian optimization для предложений, digital-twin simulation → инновационный набор. → Можно получить max при наличии NIR/Raman обработок.


● Критерий 3 — Бизнес-реализуемость (0–10):

Что показываем: модель в shadow mode с показанными прогнозами и ожидаемым эффектом (например, −30–50% брака), расчет экономии. → Если вы демонстрируете реалистичный план внедрения и расчёт ROI — высокий балл.


● Критерий 4 — Технический вклад (0–5):

Что показываем: код прототипа (XGBoost + SHAP), pipeline, тесты, оценка drift detection. → С кодом и моделями даётся максимум.


● Критерий 5 — Качество презентации (0–5):

Что показываем: чистая структура, 10–15 слайдов (по правилам), демо скриншотов dashboard, короткое видео/гиф работы модели. → Очки даёт четкая подача.



---

● Риски и митигейты (коротко)

● Data leakage → use time splits, block CV.
● Bad data quality → implement rules, sensor calibration, add missing flags.
● Operator distrust → shadow mode + обучение + простые понятные подсказки.
● Регуляторика → лог explainers, version control, IQ/OQ/PQ.


---

● Минимальный прототип / что нужно для хакатона (MVP)

● Данные: синтетика или 6–12 мес бэк-датасета → таблица batch_id × aggregated features + target purity.
● Код: Jupyter notebook с: EDA → feature engineering → XGBoost classifier/regressor → SHAP local explanations → simple recommendation rule.
● UI: static dashboard (Matplotlib/Plotly) + один demo page (Streamlit/FastAPI).
● Репозиторий: GitHub + README (how to run).






Ниже готовый Jupyter Notebook, полностью self-contained, который можно просто скопировать в файл .ipynb и загрузить на GitHub. Он включает: проверку данных, синтетику, обучение XGBoost, SHAP-анализ и демонстрацию «что если» для рекомендаций.


---

# pip install xgboost shap scikit-learn pandas matplotlib

import os
import pandas as pd
import numpy as np
from sklearn.model_selection import TimeSeriesSplit
from sklearn.metrics import roc_auc_score, mean_absolute_error
from xgboost import XGBClassifier
import shap
import matplotlib.pyplot as plt

# --- Проверка наличия данных ---
if os.path.exists("batches_aggregated.csv"):
    df = pd.read_csv("batches_aggregated.csv")
else:
    # создаём синтетический датасет
    np.random.seed(42)
    n = 800
    df = pd.DataFrame({
        "temp_mean": np.random.normal(72,3,n),
        "pH_mean": np.random.normal(7.2,0.4,n),
        "pressure_mean": np.random.normal(1.2, 0.15,n),
        "dosing_var": np.random.normal(0.02, 0.01, n),
        "torque_max": np.random.normal(40,5,n),
    })
    df["purity"] = 100 - abs(df["temp_mean"]-72)*0.8 - abs(df["pH_mean"]-7.2)*5 - df["dosing_var"]*100
    df["label_good"] = (df["purity"] >= 98).astype(int)

print("Данные загружены / сгенерированы:")
print(df.head())

# --- Разделение train/test (time-aware) ---
train = df.iloc[:640]
test = df.iloc[640:]

features = ["temp_mean","pH_mean","pressure_mean","dosing_var","torque_max"]

# --- Обучение XGBoost ---
model = XGBClassifier(
    n_estimators=200,
    max_depth=4,
    learning_rate=0.05,
    random_state=42
)
model.fit(train[features], train["label_good"])
probs = model.predict_proba(test[features])[:,1]

print("\nROC AUC на тесте:", roc_auc_score(test["label_good"], probs))

# --- SHAP Explainability ---
explainer = shap.TreeExplainer(model)
shap_vals = explainer.shap_values(test[features])
shap.summary_plot(shap_vals, test[features], show=False)
plt.savefig("shap_summary.png")  # сохраняем график для презентации
plt.close()

# --- Простая recommendation rule (локальная симуляция) ---
i = test.index[-1]
row = test.loc[i].copy()
base_prob = model.predict_proba(row[features].values.reshape(1,-1))[0,1]

suggestions = []
for feat in ["temp_mean","pH_mean","dosing_var"]:
    modified = row[features].copy()
    if feat == "temp_mean":
        modified["temp_mean"] -= 1.0
    elif feat == "pH_mean":
        modified["pH_mean"] += 0.1
    elif feat == "dosing_var":
        modified["dosing_var"] *= 0.95
    new_prob = model.predict_proba(modified.values.reshape(1,-1))[0,1]
    suggestions.append((feat, base_prob, new_prob, new_prob-base_prob))

print("\nBase prob:", round(base_prob,3))
print("Рекомендации (feature, base_prob, new_prob, delta):")
for s in sorted(suggestions, key=lambda x: -x[3]):
    print(s)

# --- Визуализация predicted vs real purity ---
plt.scatter(test["purity"], probs*100)
plt.xlabel("Real purity (%)")
plt.ylabel("Predicted P(good) * 100")
plt.title("Predicted vs Real Purity")
plt.savefig("pred_vs_real.png")
plt.show()


---

🔹 Как использовать:

1. Скопировать код в ContourA_QC.ipynb.


2. Подготовить файл batches_aggregated.csv (если есть реальные данные) или использовать синтетику.


3. Запустить Jupyter Notebook локально.


4. Сгенерируются:

ROC AUC тестовой модели;

SHAP summary график (shap_summary.png);

scatter predicted vs real purity (pred_vs_real.png);

рекомендации для последней партии («что если»).
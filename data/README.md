# Datos

Los datasets no se incluyen en el repositorio. Descárgalos de sus fuentes
originales y colócalos así antes de ejecutar los cuadernos:

- `data/kaggle/` — Stroke Prediction Dataset de Kaggle
  (https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset).
  Los cuadernos del bloque Kaggle leen y escriben aquí sus archivos
  intermedios (`df_prep.csv`, `x_train_UNDER.csv`, modelos, etc.).
- `data/nhanes/` — subconjunto curado de NHANES, ciclo L 2021–2023
  (https://wwwn.cdc.gov/nchs/nhanes/). Los cuadernos del bloque NHANES leen
  y escriben aquí sus archivos intermedios.

Orden de ejecución por bloque: EDA, Prep, train_val, XAI.

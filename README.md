# Proyecto de Machine Learning: deserción académica y niveles de obesidad

Universidad de Lima · Ingeniería de Sistemas · Curso de Machine Learning · Grupo 4

Modelos de clasificación para dos datasets públicos de UCI, con selección de variables y afinamiento de hiperparámetros con **Optuna**:

| Dataset | UCI id | Filas | Clase objetivo |
|---|---|---|---|
| [Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697) | 697 | 4 424 | `Target`: Dropout / Enrolled / Graduate (desbalanceada) |
| [Estimation of Obesity Levels Based on Eating Habits and Physical Condition](https://archive.ics.uci.edu/dataset/544) | 544 | 2 111 | `NObeyesdad`: 7 niveles de peso (balanceada con SMOTE por los autores) |

## Integrantes

| Integrante | Aporte |
|---|---|
| Fabrizio Ivan Armas Ramirez | Comparación de resultados, discusión y conclusiones |
| Antonio Alexander Sifuentes Linares | Experimentación de modelos |
| Josué Fernando Arce Mendoza | UI y primera versión del código |
| Angelyne Alvarez Carlos | Metodología, parte de experimentación, segunda versión del código |

## Estructura del repositorio

```
.
├── proyecto_ML.ipynb          # Notebook principal: todo el código del proyecto
├── datos/
│   ├── dropout/data.csv       # Dataset 697 (separador ";")
│   └── obesity/ObesityDataSet_raw_and_data_sinthetic.csv   # Dataset 544
├── figuras/                   # Gráficas generadas por el notebook
│   ├── eda_dropout.png
│   ├── eda_obesity.png
│   ├── optuna_mlp_dropout.png
│   ├── comparativa_modelos.png
│   └── matrices_confusion.png
├── resultados/
│   ├── comparativa_modelos.csv   # Métricas de todos los modelos y escenarios
│   └── seleccion_features.csv    # Efecto de SelectKBest en el mejor modelo
└── pasos_para_el_reporte.md   # Guía interna para redactar el reporte
```

El notebook lee los datos de `datos/dropout/` y `datos/obesity/`; si no encuentra los CSV, los descarga de UCI automáticamente. Los archivos sueltos en la raíz de `datos/` son copias que el notebook no usa.

## Cómo ejecutarlo

Requiere Python 3.10 o superior (se desarrolló con Python 3.13).

```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn optuna jupyter
jupyter notebook proyecto_ML.ipynb
```

Luego ejecutar todas las celdas en orden. Con la configuración por defecto (`N_TRIALS = 50` pruebas de Optuna por modelo) la ejecución completa toma alrededor de 25 minutos. Para una prueba rápida se puede reducir con una variable de entorno:

```bash
N_TRIALS=10 jupyter notebook proyecto_ML.ipynb
```

Al terminar, el notebook regenera las imágenes de `figuras/` y los CSV de `resultados/`.

## Metodología

```
carga → EDA y calidad de datos → partición 80/20 estratificada
      → pipeline (one-hot + escalado + SelectKBest + [SMOTE] + modelo)
      → afinamiento con Optuna (validación cruzada de 5 folds en train)
      → evaluación única en test → comparativa
```

- **Partición:** 80 % train, 20 % test, estratificada (`SEED = 42`). El test se usa una sola vez al final.
- **Validación:** `StratifiedKFold` de 5 folds dentro de train, con los mismos folds para todos los modelos. Se reporta media ± desviación estándar del **F1 macro**, que es también la métrica que optimiza Optuna.
- **Sin fuga de información:** todo el preprocesamiento va dentro del pipeline y se ajusta solo con los datos de entrenamiento de cada fold.
- **Selección de variables:** `SelectKBest(f_classif)`, con `k` como hiperparámetro afinado por Optuna.
- **Desbalance (Dropout):** Optuna elige para cada modelo entre `class_weight="balanced"` y SMOTE dentro del pipeline.
- **Modelos comparados:**
  - Piso: `DummyClassifier` (clase más frecuente).
  - Referencia (autores): Random Forest, base y afinado con el mismo presupuesto de Optuna que los propuestos.
  - Propuestos, Dropout: regresión logística, KNN, SVM (RBF), red neuronal MLP y Extra Trees.
  - Propuestos, Obesity: regresión logística, KNN, Extra Trees y `HistGradientBoosting`.
- **Obesity en dos escenarios:** con todas las variables y **sin `Height` ni `Weight`**, porque con ambas se calcula el IMC que define la clase. Además se entrena un árbol de decisión que solo ve el IMC para medir cuánto se explica con esa única variable.

## Resultados principales

F1 macro del mejor modelo propuesto (elegido por validación cruzada) frente a la referencia y el piso. Tabla completa en [resultados/comparativa_modelos.csv](resultados/comparativa_modelos.csv).

| Experimento | Modelo | CV F1 macro | Test F1 macro | Test accuracy |
|---|---|---|---|---|
| Dropout | Dummy (piso) | 0.222 | 0.222 | 0.499 |
| Dropout | Random Forest afinado (referencia) | 0.719 ± 0.016 | 0.711 | 0.758 |
| Dropout | **SVM afinado** | **0.728 ± 0.010** | 0.689 | 0.734 |
| Obesity, con Height y Weight | Dummy (piso) | 0.041 | 0.041 | 0.167 |
| Obesity, con Height y Weight | Random Forest afinado (referencia) | 0.934 ± 0.010 | 0.942 | 0.943 |
| Obesity, con Height y Weight | Árbol solo con IMC | 0.953 ± 0.013 | 0.952 | 0.952 |
| Obesity, con Height y Weight | **HistGradientBoosting afinado** | **0.972 ± 0.003** | 0.980 | 0.981 |
| Obesity, sin Height ni Weight | Random Forest afinado (referencia) | 0.844 ± 0.009 | 0.842 | 0.847 |
| Obesity, sin Height ni Weight | **HistGradientBoosting afinado** | **0.843 ± 0.031** | 0.838 | 0.842 |

Observaciones:

- En **Dropout** todos los modelos afinados quedan entre 0.68 y 0.73 de F1 macro en CV; la clase *Enrolled* es la más difícil de separar (F1 de 0.49 en test con el SVM, frente a 0.75 en *Dropout* y 0.83 en *Graduate*).
- En **Obesity**, un árbol que solo usa el IMC ya llega a 0.95 de F1: `Height` y `Weight` prácticamente revelan la clase. Sin ellas el desempeño baja a unos 0.84, lo que refleja mejor cuánto aportan los hábitos.
- Cerca del 77 % de las filas de Obesity son sintéticas (SMOTE de los autores), por lo que una partición aleatoria puede inflar las métricas.
- La selección de variables solo descartó features en Dropout (77 de 132 tras one-hot), con una mejora marginal de 0.004 en CV ([resultados/seleccion_features.csv](resultados/seleccion_features.csv)).


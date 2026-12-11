# Análisis Estadístico y Predicción del Riesgo de Incumplimiento Crediticio

[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/1811603c-hiram/analisis-riesgo-incumplimiento-crediticio/blob/main/notebooks/analisis_riesgo_crediticio.ipynb)

## 1. Descripción

Proyecto de análisis de datos y clasificación binaria que estudia el incumplimiento de pagos de clientes de tarjetas de crédito. Se combinan análisis exploratorio, estadística descriptiva y dos modelos: regresión logística y Random Forest.

A diferencia de una simulación, se trabaja con el conjunto histórico **Default of Credit Card Clients**, publicado por UCI Machine Learning Repository. Contiene 30,000 registros de clientes de Taiwán y una variable objetivo que indica si hubo incumplimiento en el siguiente mes.

**Pregunta de análisis:** ¿En qué medida el perfil crediticio y el historial de pagos permiten distinguir a los clientes que incumplen el pago del siguiente mes?

## 2. Objetivos

- Explorar la distribución de la variable objetivo y de las variables explicativas.
- Calcular y analizar medidas estadísticas descriptivas.
- Examinar asociaciones entre historial de pagos e incumplimiento.
- Preparar variables numéricas y categóricas evitando fuga de información.
- Entrenar y comparar regresión logística y Random Forest.
- Evaluar los modelos con métricas adecuadas para clases desbalanceadas.
- Analizar el efecto del umbral y las limitaciones de los resultados.

## 3. Conjunto de datos

| Característica | Descripción |
|---|---|
| Nombre | Default of Credit Card Clients |
| Fuente | UCI Machine Learning Repository, conjunto 350 |
| Observaciones | 30,000 |
| Variables explicativas | 23 (se excluye el identificador) |
| Variable objetivo | Incumplimiento del siguiente mes (0/1) |
| Contexto | Clientes de tarjetas de crédito de Taiwán; registros históricos de 2005 |
| Licencia | CC BY 4.0, según UCI |

La base incluye límite de crédito, edad, variables demográficas, estados de pago de seis meses, importes facturados y pagos realizados. Los importes están expresados en dólares taiwaneses (NTD).

**Fuente oficial:** https://archive.ics.uci.edu/dataset/350/default

**DOI:** https://doi.org/10.24432/C55S3H

El notebook descarga los datos automáticamente mediante `ucimlrepo`. Si el acceso a UCI falla, intenta obtener la misma base desde una copia alojada en Zenodo vinculada al DOI. No es necesario cargar manualmente un CSV.

## 4. Metodología

1. Carga y revisión de la estructura de los datos.
2. Análisis de tipos, valores faltantes, duplicados y distribución de clases.
3. Estadística descriptiva, gráficos de distribución y análisis exploratorio de estados de pago y correlaciones.
4. Separación estratificada en entrenamiento (60%), validación (20%) y prueba (20%).
5. Preprocesamiento mediante imputación, escalamiento de variables numéricas y codificación de variables categóricas.
6. Entrenamiento de regresión logística y Random Forest.
7. Selección del umbral que maximiza F1 en validación.
8. Evaluación final en prueba con Accuracy, Precision, Recall, F1, ROC-AUC y Average Precision.

La división es aleatoria y estratificada, no temporal. Se usa porque el conjunto es una tabla transversal de clientes, no una secuencia longitudinal de observaciones por cliente.

## 5. Fundamentos matemáticos y estadísticos

El documento `fundamentos_teoricos.md` desarrolla los conceptos de probabilidad, media y dispersión, correlación, regresión logística, función logística, odds y log-odds, árboles de decisión, matriz de confusión y métricas de clasificación.

## 6. Herramientas

- Python
- NumPy
- Pandas
- Matplotlib y Seaborn
- scikit-learn
- ucimlrepo
- Google Colab / Jupyter Notebook

## 7. Reproducibilidad y ejecución

### Google Colab (recomendado)

1. Abre el notebook mediante el botón **Abrir en Google Colab** de la parte superior.
2. Selecciona **Entorno de ejecución → Ejecutar todas**.
3. El notebook instalará `ucimlrepo` si hace falta y descargará los datos automáticamente.
4. Al finalizar, se generarán las métricas y gráficas.

Se requiere conexión a internet para descargar los datos.

### Ejecución local (opcional)

```bash
git clone URL_DEL_REPOSITORIO
cd NOMBRE_DEL_REPOSITORIO
python -m pip install -r requirements.txt
python -m pip install notebook
python -m notebook
```

Abre `notebooks/analisis_riesgo_crediticio.ipynb` y ejecuta todas las celdas.

## 8. Estructura del repositorio

```text
analisis-riesgo-incumplimiento-crediticio/
├── README.md
├── fundamentos_teoricos.md
├── requirements.txt
├── data/
│   └── README.md
├── notebooks/
│   └── analisis_riesgo_crediticio.ipynb
└── results/
    ├── README.md
    └── figures/
```

Los resultados se generan al ejecutar el notebook y se guardan en `results/`.

## 9. Resultados

Los valores finales de las métricas se calculan al ejecutar el notebook. No se incluyen cifras prefabricadas: esto evita presentar resultados que no hayan sido reproducidos en el entorno de ejecución. La tabla comparativa se guarda como `results/comparacion_modelos.csv`.

La comparación debe considerar conjuntamente discriminación (ROC-AUC y Average Precision), calidad de clasificación (Precision, Recall y F1) y el costo potencial de falsos positivos y falsos negativos.

## 10. Limitaciones y consideraciones éticas

- Los registros corresponden a Taiwán y a un periodo histórico de 2005; no representan automáticamente a México ni al mercado actual.
- La base es observacional y las asociaciones no demuestran causalidad.
- Una división aleatoria estratificada no equivale a una validación temporal.
- Las variables demográficas pueden introducir riesgos de discriminación; su uso real requiere evaluación legal, de equidad y gobernanza.
- F1 y ROC-AUC no sustituyen un análisis económico de costos de error, exposición, tasas y pérdidas.
- El proyecto es académico y no debe utilizarse para aprobar, rechazar o limitar crédito a personas reales.

## 11. Referencias

- Yeh, I.-C. (2009). *Default of Credit Card Clients* [Conjunto de datos]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H
- Yeh, I.-C., & Lien, C.-H. (2009). The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients. *Expert Systems with Applications, 36*(2), 2473–2480.
- UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/350/default
- scikit-learn User Guide: https://scikit-learn.org/stable/user_guide.html

**Alcance académico:** proyecto introductorio de análisis estadístico y clasificación predictiva.

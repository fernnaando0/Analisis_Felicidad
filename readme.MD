# 🌍 Análisis del Informe Mundial de la Felicidad (2005-2022)

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)
![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Library-Pandas-150458)
![Seaborn](https://img.shields.io/badge/Library-Seaborn-green)
[![Kaggle](https://img.shields.io/badge/Kaggle-DataSet-20BEFF)](https://www.kaggle.com/datasets/usamabuttar/world-happiness-report-2005-present/data)

## 📋 Descripción
Este proyecto explora la evolución de la felicidad global a lo largo de casi dos décadas. El objetivo no es solo visualizar datos, sino entender **qué factores ("drivers") influyen realmente en el bienestar** de las naciones y cómo eventos globales (como la crisis de 2008 o la pandemia) han impactado en diferentes regiones.

El análisis busca responder preguntas clave:
* ¿Es el dinero (PIB) el único factor determinante para la felicidad?
* ¿Qué regiones han mostrado mayor resiliencia ante las crisis?
* ¿Existe una "desigualdad de felicidad" oculta dentro de las regiones?

## ⚙️ Metodología
El análisis sigue un flujo de trabajo estándar de Ciencia de Datos:

1.  **ETL & Limpieza:**
    * Estandarización de nombres de columnas (snake_case).
    * Verificación de tipos de datos y manejo de nulos.
2.  **Análisis Exploratorio (EDA):**
    * Detección de outliers regionales mediante **Boxplots**.
    * Identificación de extremos históricos (máximos y mínimos por región).
3.  **Análisis Temporal:**
    * Cálculo de variaciones netas entre 2008 y 2022 para detectar tendencias estructurales.
    * Visualización de series temporales para evaluar la estabilidad regional.
4.  **Correlaciones:**
    * Generación de mapas de calor (**Heatmaps**) para identificar las variables macroeconómicas con mayor peso en el índice `Life Ladder`.

## 🗂️ Estructura del Proyecto
```text
├── data/               # Dataset original (CSV)
├── img/                # Gráficos generados para este reporte
├── src/                # Código fuente
│   └── analisis.ipynb  # Notebook principal comentado paso a paso
├── Estudio.pdf         # Pequeño Análisi de los datos obtenidos
└── README.md           # Documentación
![Wine Quality Prediction](banner.png)

# Proyecto PC1 · Predicción de calidad del vino

Proyecto académico de grupo que explora la relación entre propiedades fisicoquímicas y calidad del vino. El notebook reúne limpieza de datos, análisis exploratorio y experimentos de regresión y clasificación.

## Abre el notebook

- [Notebook del Grupo 6](notebooks/G6_PC1_Wine_Quality.ipynb)
- [Datos originales y procesados](data/)
- [Notas de instalación](Instalacion_librerias.docx)

Los datos de vinos tintos y blancos proceden de [UCI Wine Quality](https://archive.ics.uci.edu/dataset/186/wine+quality). Incluyen variables como acidez, azúcar residual, alcohol y pH, junto con una puntuación numérica de calidad.

## Ejecuta el análisis

El notebook se creó con Python 3.13.1. Desde la raíz del proyecto, crea un entorno e instala las dependencias.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt notebook
cd notebooks
python -m notebook G6_PC1_Wine_Quality.ipynb
```

El notebook lee los CSV desde `../data/`. Antes de ejecutar la sección de SQLite en otra máquina, reemplaza la ruta absoluta de `sqlite3.connect(...)` por una ruta local.

## Qué se evaluó

| Parte | En el notebook |
| --- | --- |
| Exploración | Distribuciones, valores atípicos y correlaciones |
| Preparación | Limpieza, codificación del tipo de vino y escalado |
| Exploración multivariante | PCA y agrupamiento con K-means |
| Predicción | Regresión lineal, regresión logística y árboles de decisión |
| Evaluación | MAE y RMSE en regresión, métricas de clasificación y comparación entre acierto exacto y margen de ±1 punto |

En una evaluación del árbol de decisión, el notebook registra **665 de 1.300 predicciones exactas (51,15 %)** y **1.197 dentro de un punto de la puntuación observada (92,08 %)**. La segunda cifra incluye también las predicciones exactas y usa un criterio de acierto más amplio.

El notebook explora la relación de la calidad con el alcohol y la acidez volátil. También compara los niveles de azúcar residual y dióxido de azufre entre tintos y blancos. El [análisis original](notebooks/G6_PC1_Wine_Quality.ipynb) contiene las gráficas, los modelos y las salidas.

Las dependencias principales se declaran en `requirements.in` y las de desarrollo en `dev-requirements.in`. Sus archivos `.txt` se generaron con `pip-compile`.

## Posibles mejoras

Comparar modelos con ajuste de hiperparámetros, estudiar la importancia de variables y validar los resultados en otros conjuntos de datos.

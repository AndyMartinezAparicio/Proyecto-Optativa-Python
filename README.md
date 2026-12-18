# 🚢 Análisis de datos del Titanic con Python

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.5-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

<p align="center">
  <img src="images/9.JPG" alt="Entrenamiento y evaluación del modelo de Machine Learning" width="800">
</p>

## 📚 Descripción

Proyecto final de la asignatura optativa de Python (segundo año de Ingeniería Informática, CUJAE). Analiza el dataset de pasajeros del Titanic para entender qué factores influyeron en la supervivencia y entrena un modelo de **Machine Learning** que la predice.

Dataset: [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/overview) (Kaggle), incluido en [`data/Titanic.csv`](data/Titanic.csv).

## 📊 Resultados

Modelo: **árbol de decisión** (`DecisionTreeClassifier`, `min_samples_split=10`, `ccp_alpha=0.01`) evaluado sobre el conjunto de prueba:

| Métrica | Valor |
|---|---|
| Exactitud | **88,46 %** |
| Precisión | 79,66 % |
| Tasa de detección (recall) | 83,93 % |

## 🔎 Proceso

1. **Exploración** del dataset y de la distribución de cada variable.
2. **Visualización** con matplotlib y seaborn, incluidos gráficos de correlación entre variables.
3. **Limpieza**: tratamiento de valores nulos, eliminación de columnas sin valor predictivo y codificación de variables categóricas con *dummies*.
4. **Modelado**: división 85/15 en entrenamiento y prueba, entrenamiento del árbol de decisión y evaluación con exactitud, precisión y recall.

## 🗂️ Variables del dataset

| Columna | Significado |
|---|---|
| `PassengerId` | Identificador del pasajero |
| `Survived` | `1` si sobrevivió, `0` si no |
| `Pclass` | Clase del pasaje (`1`, `2` o `3`) |
| `Name`, `Sex`, `Age` | Nombre, sexo y edad |
| `SibSp` | Hermanos o cónyuges a bordo |
| `Parch` | Padres o hijos a bordo |
| `Ticket`, `Fare`, `Cabin` | Billete, precio y cabina |
| `Embarked` | Puerto de embarque (`C`, `Q` o `S`) |

## 📸 Capturas del notebook

| | |
|---|---|
| ![Introducción](images/1.JPG) | ![Librerías](images/2.JPG) |
| ![Exploración de datos](images/3.JPG) | ![Gráficos](images/4.JPG) |
| ![Correlación](images/5.JPG) | ![Limpieza de datos](images/6.JPG) |
| ![Valores nulos](images/7.JPG) | ![Eliminación de columnas](images/8.JPG) |

## 🚀 Ejecución

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Proyecto_Final.ipynb
```

Versiones usadas: Python 3.12.3, matplotlib 3.9.0, numpy 1.26.4, seaborn 0.13.2 y scikit-learn 1.5.1.

## 👤 Autor

Andy Martínez-Aparicio González · Grupo 21 · CUJAE

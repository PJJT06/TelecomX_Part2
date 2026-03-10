# TelecomX_Part2
# Churn Prediction Analysis

Este proyecto presenta un análisis exploratorio y un modelo predictivo para identificar clientes con riesgo de cancelar un servicio (*churn*). El objetivo es comprender los factores que influyen en la cancelación y construir un modelo que permita anticipar este comportamiento.

## Objetivo

Analizar los datos de clientes para identificar patrones asociados al churn y desarrollar un modelo de clasificación que permita detectar clientes con mayor probabilidad de abandono.

## Proceso del Análisis

El análisis se desarrolló en tres etapas principales:

### 1. Preparación de Datos
- Limpieza y transformación de los datos.
- Codificación de variables categóricas.
- Conversión de variables a formato numérico.
- Manejo de valores faltantes.

### 2. Análisis de datos
 
Se tomaron variables  **tenure (antigüedad del cliente)** y **Charges.Total (gasto acumulado)** tienen una relación importante con la cancelación del servicio.

### 3. Modelado Predictivo
Se implementaron dos modelos de clasificación:

- Decision Tree
- Random Forest

Ambos modelos se entrenaron considerando el desbalance de la variable *Churn*.

El modelo **Random Forest** obtuvo mejores resultados en métricas como precisión, F1-score y AUC-ROC, por lo que se considera el modelo más adecuado para identificar clientes en riesgo.

## Variables más importantes

El análisis de importancia de características indicó que las variables más influyentes son:

- `tenure`
- `Charges.Total`
- `Contract`
- `InternetService`
- `Charges.Monthly`

## Principales Conclusiones

- Los clientes con **menor antigüedad** tienen mayor probabilidad de cancelar el servicio.
- Los clientes con **contratos mensuales** presentan mayor riesgo de churn.
- El gasto acumulado también influye en la probabilidad de abandono.

## Posibles Mejoras

- Optimizar hiperparámetros del modelo Random Forest.
- Probar otros algoritmos de clasificación.
- Implementar estrategias de balanceo de clases más avanzadas.

## Tecnologías utilizadas

- Python
- Pandas
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook

---

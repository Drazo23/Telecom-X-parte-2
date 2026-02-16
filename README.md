# Telecom X – Predicción de Cancelación de Clientes (Churn)
## Descripción del proyecto

Este proyecto tiene como objetivo analizar los factores que influyen en la cancelación de clientes (Churn) en la empresa Telecom X y desarrollar modelos predictivos que permitan identificar clientes con alto riesgo de abandono.

El trabajo incluye:

- Limpieza y preparación de datos

- Análisis exploratorio

- Transformación de variables

- Entrenamiento de modelos de Machine Learning

- Evaluación de desempeño

- Análisis de variables relevantes

- Recomendaciones estratégicas de retención

## Dataset

El conjunto de datos contiene información sobre:

- Datos demográficos de los clientes

- Servicios contratados

- Información de facturación

- Antigüedad del cliente

- Estado de cancelación (Churn)

Los datos fueron previamente limpiados, estandarizados y transformados para su uso en modelos predictivos.

## Metodología
### Preparación de datos

- Eliminación de valores nulos

- Codificación de variables categóricas (One-Hot Encoding)

- Análisis de balance de clases

- División del dataset en entrenamiento (70%) y prueba (30%)

- Normalización de variables para modelos sensibles a escala

## Modelos utilizados

Se entrenaron dos modelos de clasificación:

- Regresión Logística

- Árbol de Decisión

## Métricas Evaluación

Se utilizaron las siguientes métricas:

- Accuracy

- Precision

- Recall

- F1-score

- Matriz de confusión

El modelo de Regresión Logística presentó el mejor desempeño.

## Principales hallazgos
### Factores asociados a mayor cancelación

- Servicio de Internet por fibra óptica

- Altos cargos mensuales y gasto total

- Facturación electrónica

- Método de pago Electronic Check

- Baja antigüedad del cliente

- Clientes adultos mayores

### Factores asociados a retención

- Mayor tiempo de permanencia (tenure)

- Contratos de largo plazo (1 y 2 años)

- Servicios de soporte técnico y seguridad

## Recomendaciones

- Incentivar contratos a largo plazo

- Implementar acciones de retención para clientes nuevos

- Monitorear clientes con altos cargos mensuales

- Evaluar la experiencia del servicio de fibra óptica

- Promover servicios de soporte técnico

## Tecnologías utilizadas

- Python

- Pandas

- NumPy

- Matplotlib / Seaborn

- Scikit-learn

- Google Colab


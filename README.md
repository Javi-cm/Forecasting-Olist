# Forecasting de demanda diaria – Olist

## Descripción

El presente proyecto evalúa modelos de pronóstico puntual y probabilístico para anticipar la cantidad diaria de pedidos registrados en Olist, con un horizonte de siete días.

## Datos

Se utiliza la base pública Brazilian E-Commerce Public Dataset by Olist, disponible en Kaggle.

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Metodología

- Preprocesamiento y análisis exploratorio de series temporales.
- Validación temporal mediante Rolling-Origin.
- Modelos estadísticos: ARIMA, SARIMA y SARIMAX.
- Machine Learning: Ridge, Random Forest, Gradient Boosting y LightGBM.
- Optimización de hiperparámetros mediante Optuna.
- Combinación de modelos mediante Ensemble.
- Forecasting probabilístico y calibración de intervalos predictivos.
- Análisis de robustez y sensibilidad.

## Principales resultados

| Indicador | Modelo | Resultado |
|---|---|---:|
| Menor MAE en validación | Ensemble | 31.33 |
| Menor MAE en test | SARIMAX | 38.09 |
| Menor RMSE en test | Ensemble | 53.87 |
| Mejor cobertura probabilística | SARIMAX calibrado | 80.22 % |

## Reproducibilidad

El notebook puede ejecutarse en Google Colab. Contiene las etapas de descarga de datos, preprocesamiento, entrenamiento, validación y evaluación de los modelos.

Los resultados corresponden a un estudio empírico exploratorio, sin validación externa.

## Autor

Javier Cuba

Maestría en Ciencia de Datos – Universidad Nacional de Ingeniería

Curso: Forecasting, 2026.

# Determinación del Valor de Mercado de Vehículos — Rusty Bargain

## Descripción del Proyecto
Desarrollo de un modelo de regresión para la aplicación Rusty Bargain, que estima el valor de mercado de vehículos a partir de especificaciones técnicas e historial de precios.

## Objetivos del Proyecto
La empresa prioriza:
1. Calidad de la predicción
2. Velocidad de respuesta
3. Tiempo de entrenamiento

## Algoritmos Evaluados
- Regresión Lineal (prueba de cordura)
- RandomForestRegressor
- LightGBM
- CatBoost

## Preprocesamiento y Limpieza
- Imputación de valores faltantes usando medias agrupadas por año y marca
- Eliminación de valores atípicos de potencia (>1000 HP)
- Eliminación de variables no informativas (fechas, códigos postales)

## Resultados
Modelo recomendado: LightGBM

- R²: 0.685
- RMSE: 2505.45
- Tiempo de ejecución: ~9 segundos

LightGBM ofreció el mejor equilibrio entre precisión, velocidad y tiempo de entrenamiento.

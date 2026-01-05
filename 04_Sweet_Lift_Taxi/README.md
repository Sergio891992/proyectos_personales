# Predicción de Pedidos de Taxis — Sweet Lift Taxi

## Descripción del Proyecto
Análisis de datos históricos de pedidos de taxis en aeropuertos para predecir la demanda de la próxima hora y optimizar la asignación de conductores.

## Análisis de Series Temporales
- Tendencia creciente de marzo a agosto
- Estacionalidad diaria con ciclos de 24 horas

## Modelado
Se evaluaron modelos de persistencia y aprendizaje automático.
El 10% final del conjunto de datos se utilizó como prueba.

Métrica objetivo: RMSE < 48

## Resultados
- Modelo de persistencia: RMSE = 37.26
- RandomForestRegressor: RMSE = 38.82
- DecisionTreeRegressor optimizado: RMSE = 36.95

El modelo de persistencia fue el más eficaz para predicciones inmediatas de una hora. Para horizontes mayores, se recomienda RandomForest.

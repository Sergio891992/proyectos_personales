# Predicción de Fuga de Clientes — Beta Bank

## Descripción del Proyecto
Este proyecto desarrolla un modelo de aprendizaje supervisado para predecir si un cliente abandonará Beta Bank en el futuro cercano. El enfoque principal se centra en la gestión del desequilibrio de clases para mejorar la fiabilidad de las predicciones.

La retención de clientes resulta más rentable que la adquisición de nuevos. El análisis utiliza datos históricos del comportamiento de los clientes y la terminación de contratos para identificar a los usuarios con mayor riesgo de abandono.

## Tecnologías y Herramientas
- Lenguaje: Python
- Librerías: pandas, scikit-learn, matplotlib
- Preprocesamiento:
  - Escalado de características con StandardScaler
  - Codificación de variables categóricas mediante get_dummies

## Metodología y Manejo del Desequilibrio de Clases
Se identificó un desbalance significativo en la variable objetivo:
- Clase 0: 7963
- Clase 1: 2037

Se evaluaron tres enfoques:
1. Ajuste de peso de clase (class_weight='balanced')
2. Sobremuestreo (oversampling)
3. Submuestreo (undersampling)

## Resultados
Modelo seleccionado: DecisionTreeClassifier con sobremuestreo y profundidad máxima de 4.

- F1-score: 0.59
- AUC-ROC: 0.835
- Accuracy: 77%

El modelo permite diferenciar eficazmente entre clientes que abandonan y clientes que permanecen, facilitando estrategias de fidelización.

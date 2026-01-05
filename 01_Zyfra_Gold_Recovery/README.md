# Optimización del Procesamiento de Oro — Proyecto Zyfra

## Objetivo del Proyecto
El objetivo de este proyecto es proponer soluciones tecnológicas basadas en análisis de datos y machine learning para incrementar la eficiencia en el procesamiento de oro de la empresa Zyfra.

El análisis se centra en predecir la recuperación del oro a lo largo de distintas etapas del proceso de purificación, evaluando el comportamiento de los minerales y optimizando la toma de decisiones operativas.

---

## Datos Utilizados
Se trabajó con tres conjuntos de datos:
- Conjunto de entrenamiento  
- Conjunto de prueba  
- Dataset completo  

Los datos abarcan diversas etapas del proceso de purificación del mineral.

### Validación del Cálculo de Recuperación
Durante la fase de preparación, se realizó una validación del cálculo de la recuperación del oro.  
Se obtuvo un Error Absoluto Medio (EAM) de **120.03** respecto a los valores registrados, lo que llevó a priorizar el uso del dataset base para asegurar la confiabilidad del análisis.

---

## Preprocesamiento y Análisis Exploratorio
El tratamiento de datos incluyó:
- Imputación de valores ausentes utilizando la mediana de cada columna.
- Transformación de la variable temporal al formato adecuado.
- Verificación de la consistencia entre los conjuntos de entrenamiento y prueba.

### Hallazgos Principales
- **Oro (Au):** La pureza aumenta progresivamente desde la materia prima (7.57) hasta el concentrado final (40.02).
- **Plata (Ag):** La concentración disminuye después de la etapa rougher, ya que no es el objetivo principal del proceso.
- **Plomo (Pb):** Su presencia aumenta junto con la del oro, alcanzando un promedio final de 9.1.
- **Partículas:** Se validó que el tamaño de las partículas en los conjuntos de entrenamiento y prueba presenta distribuciones similares, evitando sesgos en los modelos.

---

## Modelado y Evaluación
Se evaluaron modelos de regresión para predecir la recuperación del mineral.

El modelo seleccionado fue **Decision Tree Regressor**, con los siguientes resultados:
- Profundidad óptima: 9  
- Coeficiente de determinación (R²): 0.897  
- RMSE: 0.654  

### Métrica de Evaluación Final
La métrica principal utilizada fue el **sMAPE (Error Porcentual Absoluto Medio Simétrico)**:
- sMAPE Rougher: 2.13%  
- sMAPE Final: 31.65%  
- sMAPE Total Final: 24.27%  

---

## Conclusiones y Recomendaciones
El error final del 24.27% se considera relevante dadas las grandes cantidades de material procesado.

Se recomienda:
- Explorar la mejora del modelo mediante el escalado de la variable objetivo.
- Analizar el procesamiento de los residuos (tailings) para la recuperación de metales secundarios.
- Gestionar cuidadosamente los valores atípicos, ya que, aunque fueron escalados para preservar información sobre ganancias y pérdidas, tienen un impacto significativo en los cálculos de eficiencia.

---

## Analogía del Proceso
Este proceso puede compararse con un sistema de filtración de agua en varias etapas: el análisis busca determinar cuánta pureza se gana en cada filtro y cuántos sedimentos se pierden, permitiendo ajustar el sistema para obtener la mayor cantidad posible de material limpio con el menor desperdicio.

---

## Notas Finales
Este proyecto tiene fines analíticos y educativos y busca demostrar el uso de técnicas de análisis de datos y machine learning aplicadas a procesos industriales reales.

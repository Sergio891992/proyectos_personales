# Clasificación de Imágenes y Visión Artificial — Predicción de Edad

## Descripción del Proyecto
Implementación de una red neuronal convolucional para predecir la edad de personas a partir de imágenes faciales, apoyando procesos de verificación de edad en retail.

## Arquitectura del Modelo
Transfer learning con ResNet50 preentrenada en ImageNet:
- Backbone: ResNet50 sin capas superiores
- GlobalAveragePooling2D
- Capa densa de salida para regresión
- Optimizador Adam (learning rate = 0.0005)

## Entrenamiento
- Dataset: 7591 imágenes con edad real
- Aumentación de datos con ImageDataGenerator
- Entrenamiento en entorno GPU

## Resultados
Objetivo: MAE < 8

- MAE entrenamiento: 3.54
- MAE validación: 7.10 (época 7)

El modelo cumple los estándares requeridos. Se recomienda early stopping en la época 7 para evitar sobreajuste.

# Sistema de Recomendación con Redes Neuronales desde Cero

Este proyecto forma parte del Proyecto 3 del curso de Inteligencia Artificial. El objetivo principal es implementar una red neuronal desde cero utilizando únicamente NumPy, con el fin de predecir valoraciones de usuarios en una plataforma de streaming. El desarrollo incluye desde la carga y procesamiento de datos hasta la evaluación comparativa con modelos tradicionales.

## Objetivos

- Implementar redes neuronales sin utilizar frameworks externos como TensorFlow o PyTorch.
- Aplicar algoritmos de optimización como gradiente descendente y regla delta.
- Evaluar diferentes arquitecturas y funciones de activación.
- Comparar el rendimiento con modelos base como regresión lineal y softmax.
- Generar componentes reutilizables para el proyecto final.

## Arquitectura del Modelo

- Entrada: Representación BoW (Bag of Words) de títulos y etiquetas de películas.
- Capas ocultas: Dos capas densas con activaciones ReLU, Tanh y Sigmoid.
- Salida: Clasificación por década de lanzamiento.
- Inicialización de pesos: Xavier y He.
- Optimización: Gradiente descendente manual.

## Datos

Se utilizan archivos CSV simulados que contienen información de películas, etiquetas y valoraciones. Los datos se procesan desde un archivo ZIP y se enriquecen con etiquetas para mejorar la representación textual.

## Resultados

| Modelo                        | Precisión en Test |
|------------------------------|-------------------|
| Red Neuronal (base)          | 0.9929            |
| Regresión Logística (sklearn)| 0.9936            |
| Softmax NumPy                | 0.9738            |

Se realizaron visualizaciones de curvas de entrenamiento (precisión y pérdida) y se generó una matriz de confusión para evaluar el desempeño por clase.

## Experimentación

Se probaron múltiples configuraciones:

- Arquitecturas: pequeña (64-32), base (128-64), grande (256-128).
- Activaciones: ReLU, Tanh, Sigmoid.
- Inicializaciones: He y Xavier.
- Tasas de aprendizaje: 0.01, 0.05, 0.1.

Los resultados se almacenaron en un archivo CSV para facilitar la comparación.

## Aplicación adicional

Se implementó una red neuronal para predicción de ratings simulados entre usuarios y películas, y se comparó con un modelo de regresión lineal.

## Limitaciones

- La implementación no incluye regularización ni entrenamiento por lotes dinámico.
- No se utiliza GPU ni técnicas avanzadas como embeddings o dropout.

## Futuras Mejoras

- Migración a frameworks como TensorFlow o PyTorch.
- Uso de embeddings para usuarios e ítems.
- Entrenamiento en GPU.
- Incorporación de técnicas como batch normalization y regularización.

## Estructura del Notebook

- Carga y procesamiento de datos.
- Vectorización textual.
- Implementación de red neuronal desde cero.
- Entrenamiento y evaluación.
- Comparación con modelos base.
- Experimentación con hiperparámetros.

## Autores

Grupo 6:
- María Fernanda Aguirre Aguirre
- Sebastián Nicolas Diaz Ribadeneira
- Edgar Ricardo García Ortiz
- Alejandra Carolina Montenegro Fernández
- Yadira Emperatriz Paguay Méndez
- María Sol Vásquez Córdova

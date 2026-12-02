# 01 — Digit Recognition

Primer experimento de NeuroForge: construir y comprender una red neuronal que clasifique números manuscritos del 0 al 9.

## Objetivos

- Explorar el dataset de dígitos de scikit-learn (imágenes de 8 × 8 píxeles).
- Construir una red neuronal con PyTorch.
- Comprender pesos, sesgos, funciones de activación, pérdida, backpropagation y optimización.
- Evaluar la generalización con datos separados del entrenamiento.
- Realizar inferencias y desarrollar una interfaz para dibujar números.
- Documentar resultados reproducibles y, posteriormente, evaluar la robustez del modelo en un entorno autorizado.

## Plan de trabajo

- [ ] Preparar el entorno Python.
- [ ] Explorar y preparar el dataset.
- [ ] Definir la arquitectura.
- [ ] Entrenar el modelo.
- [ ] Evaluar el rendimiento.
- [ ] Realizar predicciones.
- [ ] Crear una interfaz de dibujo.
- [ ] Documentar evidencias.

## Estructura

| Directorio | Finalidad |
|---|---|
| src/ | Código de preparación de datos, modelo, entrenamiento y evaluación. |
| models/ | Artefactos generados por el entrenamiento (no versionados por defecto). |
| web/ | Interfaz de dibujo e inferencia. |
| security/ | Pruebas de seguridad futuras, según el avance de la formación. |
| evidence/ | Resultados, gráficas y evidencias verificadas. |

Estado: estructura inicial. Todavía no existe un modelo entrenado.

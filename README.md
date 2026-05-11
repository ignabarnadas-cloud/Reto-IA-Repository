# Detección de Voz Falsa mediante Inteligencia Artificial

Proyecto de Machine Learning centrado en la detección de audios falsos mediante técnicas de procesamiento de audio e Inteligencia Artificial.

El objetivo principal del trabajo es diferenciar entre audios reales y sintéticos utilizando extracción de características acústicas y modelos de clasificación como Logistic Regression, Random Forest y XGBoost.

Además del rendimiento en laboratorio, el proyecto analiza la capacidad de generalización de los modelos frente a escenarios Out-Of-Domain (OOD), evaluando robustez ante distintos idiomas, acentos y condiciones acústicas.

---

## Autores

- Ignasi Barnadas  
- Silvia Bayés  
- Gabriela Martín  

---

## Tecnologías utilizadas

- Python
- Scikit-learn
- XGBoost
- Librosa
- NumPy
- Pandas
- Matplotlib

---

## Estructura del repositorio

```text
├── README.md
└── Reto_IA_Telefonica_IBC.ipynb
```

- `README.md` → Documentación general del proyecto.
- `Reto_IA_Telefonica_IBC.ipynb` → Notebook principal con el análisis, entrenamiento y evaluación de modelos.

---

## Principales resultados

- XGBoost fue el modelo con mejor rendimiento global.
- El entrenamiento híbrido mejoró la robustez frente a domain shift.
- El proyecto confirmó la importancia de la generalización en detección de voz falsa.

---

## Proyecto académico

Desarrollado para el reto de Inteligencia Artificial de Telefónica Innovación Digital.
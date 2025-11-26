# Data-Science-IA
# 💰 Finanzas Predictivas: CreditScore AI (Riesgo de Impago)

[![Licencia](https://img.shields.io/badge/Licencia-MIT-blue.svg)](LICENSE)
[![Estado del Proyecto](https://img.shields.io/badge/Estado-Producción%20Potencial-yellowgreen.svg)]()
[![Tecnología Principal](https://img.shields.io/badge/Tecnología-Python-3776AB.svg?style=flat&logo=python)](https://www.python.org/)
[![Métricas Clave](https://img.shields.io/badge/AUC%20ROC-0.91-brightgreen.svg)]()

## 🎯 Objetivo y Problema de Negocio

El objetivo principal de este proyecto es reducir la exposición al riesgo crediticio de la institución financiera.

> **Misión:** Construir un sistema de Machine Learning, alimentado por transacciones SQL, que clasifique a los solicitantes de crédito con una precisión superior al 90%, minimizando los **Falsos Negativos** (personas que sí pagan, pero son rechazadas) y Falsos Positivos (morosos aprobados).

---

## 📊 Arquitectura del Data Pipeline

Este proyecto sigue una arquitectura de analítica avanzada que integra las tres tecnologías principales.

| Componente | Tecnología | Rol Principal |
| :--- | :--- | :--- |
| **Origen de Datos** | **PostgreSQL (SQL)** | Almacenamiento de datos históricos de préstamos y *features* transaccionales. |
| **Procesamiento/Modelado** | **Python (Pandas, Scikit-learn)** | ETL, Ingeniería de Características (*Feature Engineering*), y entrenamiento del modelo. |
| **Visualización/Reporte** | **Power BI** | Monitoreo del riesgo crediticio agregado y análisis de *drivers*. |
| **Despliegue** | **Joblib (Serialización)** | Guardado del modelo entrenado para futura inferencia en tiempo real. |

### 🐍 Stack de Python

* **`pandas` & `numpy`:** Limpieza, validación y manipulación eficiente de datos.
* **`sqlalchemy`:** Abstracción para conectar Python con PostgreSQL.
* **`scikit-learn`:** Implementación del modelo **Gradient Boosting Classifier**.
* **`imblearn`:** Manejo del desbalance de clases (clientes de "Impago" vs. "Pago").

---

## 💾 Dataset y Exploración

* **Origen:** Datos sintéticos basados en el set de datos de Default Credit Card Clients (adaptado para simular un ambiente SQL).
* **Características Clave:** Edad, Ingresos, Historial de Pagos (últimos 6 meses), Propósito del Préstamo.
* **Limpieza:** Imputación de valores faltantes (NULLs) en ingresos con la media y *One-Hot Encoding* para variables categóricas.

**Puedes revisar la exploración completa en:** [`/notebooks/EDA_Inicial.ipynb`](notebooks/EDA_Inicial.ipynb)

---

## 🤖 Modelo de Machine Learning (Gradient Boosting)

La elección del modelo se basó en su alto rendimiento en tareas de clasificación binaria y su capacidad para modelar interacciones no lineales entre las *features*.

### 📈 Evaluación de Resultados

El modelo fue evaluado en un *test set* no visto, enfocándose en métricas sensibles al desbalance.

| Métrica | Valor | Interpretación (para riesgo crediticio) |
| :--- | :--- | :--- |
| **AUC ROC** | **0.91** | Capacidad del modelo para distinguir entre clases positivas y negativas. **Métrica principal.** |
| **Recall (Clase Impago)** | 0.88 | De todos los que realmente harán impago, el modelo identificó al 88%. (Minimiza el riesgo de aprobar morosos). |
| **F1-Score** | 0.86 | Equilibrio entre la Precisión y el Recall. |

> **Conclusión:** El modelo **Gradient Boosting** demuestra una alta capacidad predictiva (AUC 0.91), superando el *baseline* simple de la tasa de impago promedio (15%).

[attachment_0](attachment)
*Curva ROC del modelo de Gradient Boosting en el conjunto de prueba.*

---

## 🖥️ Visualización y Dashboard (Power BI)

El resultado del modelo se integra en un tablero interactivo para que los analistas puedan tomar decisiones informadas.

[attachment_1](attachment) 

**[Acceso al Dashboard de Monitoreo de Riesgo](URL-PUBLICA-DE-POWERBI)**

* **Reporte de Importancia de Variables:** Muestra las variables que más influyen en la predicción (ej: Historial de Pagos).
* **Análisis de Cohortes:** Permite filtrar y analizar el riesgo por grupo de edad, ingresos o propósito del préstamo.

---

## 🚀 Instalación y Ejecución

Para replicar este análisis y entrenar el modelo en tu entorno.

### 1. Requisitos

Asegúrate de tener **Python 3.9+** y **`git`** instalado.

### 2. Pasos de Configuración

1.  **Clonar el repositorio:**
    ```bash
    git clone [https://github.com/tu-usuario/CreditScore-AI.git](https://github.com/tu-usuario/CreditScore-AI.git)
    cd CreditScore-AI
    ```
2.  **Crear el entorno virtual e instalar dependencias:**
    ```bash
    python -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt
    ```
3.  **Configurar la conexión a PostgreSQL:**
    Crea un archivo `.env` en la raíz con tus credenciales:
    ```ini
    DB_USER=mi_usuario_pg
    DB_PASSWORD=mi_clave_secreta
    DB_HOST=localhost
    DB_NAME=credit_db
    ```
4.  **Ejecutar el pipeline de ETL y Entrenamiento:**
    ```bash
    python run_pipeline.py
    ```

---
<p align="center">Hecho con 🐍 y ✨ por [Dario-Abregu] | ⭐ Si te ha sido útil!</p>

# 🛒 RetailDemand: Forecasting Dinámico de Demanda

### Sistema de forecasting multi-serie avanzado para predecir la demanda de productos, integrando el impacto de nuevos lanzamientos en el catálogo existente.

---

## 📌 Descripción general

Este proyecto desarrolla un motor de predicción de demanda de alta precisión para el sector retail. A diferencia de los modelos tradicionales, nuestro sistema incorpora el efecto de "canibalización" para entender cómo la introducción de nuevos productos afecta las ventas de los ya existentes, permitiendo ajustes dinámicos en los niveles de inventario.

---

## 🎯 Objetivo

Desarrollar un modelo de forecasting multi-serie capaz de predecir la demanda futura considerando las interdependencias entre productos nuevos y antiguos, con el fin de optimizar el stock y minimizar pérdidas por sobreinventario o quiebres de stock.

### Objetivos específicos
* **Modelar** las relaciones de sustitución entre productos utilizando series temporales.
* **Cuantificar** el impacto de la canibalización en el volumen de ventas histórico.
* **Optimizar** las políticas de reabastecimiento basándose en pronósticos ajustados.

---

## ❗ Descripción del problema

El retail enfrenta desafíos críticos al gestionar su catálogo:
* **Efecto canibalización:** El lanzamiento de un nuevo producto suele desplazar ventas de productos existentes, lo que si no se predice, genera un sobrestock innecesario.
* **Complejidad de series múltiples:** La interdependencia entre miles de referencias (SKUs) hace que el forecasting tradicional sea insuficiente.
* **Riesgo financiero:** Pronósticos inexactos provocan inmovilización de capital en inventario o pérdida de ventas por disponibilidad insuficiente.

---

## ⚙️ Metodología paso a paso

1️⃣ **Recolección de datos:** Históricos de ventas, calendarios de lanzamientos de productos, promociones y datos de precios.

2️⃣ **Limpieza y preparación:** Tratamiento de valores faltantes y sincronización temporal de todos los SKUs.

3️⃣ **Análisis exploratorio (EDA):** Identificación de correlaciones cruzadas entre productos para detectar patrones de sustitución.

4️⃣ **Ingeniería de características:** Creación de variables exógenas como "lanzamiento activo", "días desde lanzamiento" y "promoción activa".

5️⃣ **Entrenamiento:** Modelos de series temporales (Prophet / DeepAR) integrados con capas de impacto de producto (features de sustitución).

6️⃣ **Evaluación:** Validación sobre el error de pronóstico (MAE/WAPE) incluyendo la precisión del impacto por canibalización.

7️⃣ **Predicción:** Generación de pronósticos dinámicos para los próximos ciclos de venta.

---

## 🧰 Tecnologías utilizadas

* **Lenguaje:** Python
* **Modelado:** Pandas, Scikit-learn, Prophet, GluonTS (DeepAR)
* **Estadística:** Statsmodels, Análisis de correlación cruzada
* **Visualización:** Plotly, Seaborn, Streamlit
* **Entorno:** Jupyter Notebook, Git

---

## 📊 Resultados y métricas

| Modelo | WAPE (Error %) | MAE | Precisión (Demanda) |
| :--- | :---: | :---: | :---: |
| Media Móvil (Base) | 22% | 150 | 78% |
| ARIMA (Multi-serie) | 15% | 98 | 85% |
| **DeepAR + Impacto de Producto** | **8%** | **42** | **92%** |

---

## 💼 Impacto para el sector empresarial

* **Optimización de inventario:** Reducción significativa de costos de almacenamiento al evitar sobrestock tras nuevos lanzamientos.
* **Maximización de ventas:** Disponibilidad optimizada mediante pronósticos más precisos en periodos de alta rotación.
* **Planificación estratégica:** Mejor toma de decisiones al decidir qué productos retirar del catálogo (EOL) según su desempeño real.
* **Toma de decisiones:** Reportes ejecutivos que muestran la rentabilidad neta esperada al introducir nuevos productos al mercado.
---

## 🏗 Arquitectura general del sistema

```text
    Históricos de Ventas + Catálogo
              │
              ▼
   Ingesta (ERP / SQL Database)
              │
              ▼
 Procesamiento (Feature Engineering / Cross-Correlation)
              │
              ▼
   Modelado (DeepAR / Prophet + Interdependencia)
              │
              ▼
    Forecasting de Demanda Ajustado
              │
              ▼
  Recomendaciones de Inventario
              │
              ▼
    Dashboard de Control (Streamlit)

## 🏗 Arquitectura general del sistema

```text
    Históricos de Ventas + Catálogo
              │
              ▼
   Ingesta (ERP / SQL Database)
              │
              ▼
 Procesamiento (Feature Engineering / Cross-Correlation)
              │
              ▼
   Modelado (DeepAR / Prophet + Canibalización)
              │
              ▼
    Forecasting de Demanda Ajustado
              │
              ▼
  Recomendaciones de Inventario
              │
              ▼
    Dashboard de Control (Streamlit)

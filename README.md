<div align="center">

# 🚦 Observatorio de Riesgo Vial de Xalapa: Pronóstico de Accidentes de Tránsito (TDSP)

**Primera versión de un observatorio reproducible de seguridad vial para Xalapa, Veracruz, desarrollado bajo la metodología *Team Data Science Process* (TDSP) con datos abiertos del INEGI (2015–2025) y modelado de series de tiempo SARIMA.**

![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=for-the-badge)
![Metodología](https://img.shields.io/badge/Metodología-TDSP%20(Microsoft)-0969da?style=for-the-badge)
![Datos](https://img.shields.io/badge/Datos-INEGI%20ATUS%20%7C%2023%2C897%20Accidentes-20beff?style=for-the-badge)
![Lenguaje](https://img.shields.io/badge/Lenguaje-R%20%7C%20RStudio-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Mejor Modelo](https://img.shields.io/badge/Mejor%20Modelo-SARIMA%20%7C%20MAPE%206.0%25-8250df?style=for-the-badge)

</div>

---

## 📌 Descripción del Proyecto

En Xalapa, Veracruz, no existe una herramienta pública que permita anticipar cuántos accidentes de tránsito ocurrirán en los próximos meses, lo que limita la planeación preventiva de operativos y campañas viales. Este proyecto aplica las cinco fases de la metodología **TDSP (*Team Data Science Process*)** sobre **23,897 accidentes registrados entre 2015 y 2025** en la base **ATUS del INEGI**, integrando un análisis de patrones temporales (*reloj del riesgo*), evolución por tipo de siniestro y un pronóstico mensual para **2026**.

### ❓ Preguntas de Investigación

1. **¿Cuántos accidentes de tránsito se esperan cada mes en Xalapa durante los próximos meses?**
2. **¿Qué patrones siguen los accidentes en la ciudad a lo largo del tiempo y en qué días y horas se concentran?**

### 🎯 Beneficiarios Potenciales
* **Dirección de Tránsito y Seguridad Vial de Xalapa:** Planeación de agentes, operativos en horas pico y vigilancia nocturna.
* **Protección Civil, Universidad Veracruzana y ciudadanía:** Prevención focalizada en meses y horarios de mayor riesgo.

---

## 🔄 Ciclo de Vida y Roles (Metodología TDSP)

```mermaid
flowchart LR
    A["1. Comprensión del Negocio<br/>Carta de proyecto, alcance<br/>y métricas de éxito"] --> B["2. Adquisición y Comprensión<br/>INEGI ATUS (2015–2025)<br/>Cambios de nivel y Reloj del Riesgo"]
    B --> C["3. Modelado<br/>7 modelos de series de tiempo<br/>Ganador: SARIMA (MAPE 6.0%)"]
    C --> D["4. Despliegue<br/>Scripts reproducibles en R<br/>y tabla pronostico_2026.csv"]
    D --> E["5. Aceptación del Cliente<br/>Validación de métricas<br/>y limitaciones"]
```

### Distribución de los 8 Roles TDSP

| Integrante | Roles desempeñados |
| :--- | :--- |
| **Vanessa Guadalupe Méndez Lara** | *Data Scientist*, *Data Engineer*, *Machine Learning Engineer* |
| **Vanessa Lizeth Rivera Baez** | *Data Analyst*, *Product Owner*, *Process Expert*, *Project Manager*, *Team Manager* |

---

## 🗂️ Adquisición, Calidad y Patrones Exploratorios

### Conjuntos de Datos (INEGI — ATUS, Xalapa 2015–2025)
Se descargaron tres tablas resumidas mediante la consulta interactiva del INEGI, procesadas en **R** (`readxl`, `data.table`, `ggplot2`) y validadas con **100% de consistencia** entre totales anuales (de `800` accidentes en 2015 a `4,065` en 2025):

* **Serie mensual:** 132 meses (`2015–2025`) para el modelado predictivo.
* **Reloj del riesgo:** 7 archivos (uno por día de la semana) desagregados por hora y año.
* **Tipo de accidente:** Distribución porcentual anual por categoría de siniestro.

### Hallazgos Clave de Exploración
* **Cambios estructurales de nivel:** La serie presenta saltos abruptos que se sostienen en el tiempo (hipótesis de cambios en el registro/reporte y efecto pandemia), críticos para evitar pronósticos sesgados:

| Periodo | Promedio mensual | Evento observado |
| :--- | :---: | :--- |
| **Ene 2015 – Sep 2017** | 74 | Nivel base inicial de la serie |
| **Oct 2017 – Mar 2020** | 257 | Salto abrupto de 72 a 327 accidentes |
| **Abr 2020 – Jun 2024** | 154 | Caída por pandemia que no retornó al nivel previo |
| **Jul 2024 – Dic 2025** | 325 | Salto abrupto de 133 a 272 accidentes |

* **Reloj del riesgo (días y horas):**
  * Mayor concentración **de lunes a viernes entre 8:00–9:00 h y 14:00–15:00 h** (entrada y salida laboral/escolar). El pico máximo se registra el **miércoles a las 9:00 h**, mientras que viernes y sábado alcanzan su punto más alto a las **14:00 h**.
  * **Siniestralidad nocturna (22:00–5:59 h):** Aunque el domingo concentra menos accidentes totales (`9%`), presenta la mayor proporción nocturna (**22.4%**), seguido del sábado (**17.2%**), frente a **7.6%–9.1%** de lunes a jueves.
* **Evolución por tipo de accidente (2015 → 2025):**
  * Colisión con vehículo automotor: **61.2% → 74.8%**
  * Colisión con motocicleta: **8.2% → 17.6%** *(segundo tipo más común en 2025)*
  * Colisión con objeto fijo: **18.5% → 4.9%**
  * Atropellamiento (peatón): **8.6% → 1.0%**

---

## 🤖 Modelado y Comparativa de Pronóstico

Se entrenaron **7 modelos** con los 126 meses de **enero 2015 a junio 2025**, incorporando **3 variables indicadoras de cambio de nivel** (`oct. 2017`, `abr. 2020`, `jul. 2024`), y se evaluaron sobre el periodo de prueba de **julio a diciembre 2025**:

| Modelo | Especificación | MAE | RMSE | MAPE (%) |
| :--- | :--- | :---: | :---: | :---: |
| **M6. SARIMA con estacionalidad forzada y cambios de nivel** *(Elegido)* | `ARIMA(2,0,0)(2,1,0)[12]` + *level shifts* | **21.7** | 29.7 | **6.0%** |
| **M2. ETS automático** | `ETS(A,N,N)` | **21.7** | **25.5** | 6.3% |
| **M4. ARIMA con cambios de nivel** | `ARIMA(1,0,0)` + *level shifts* | 34.8 | 42.6 | 9.5% |
| **M5. SARIMA automático con cambios de nivel** | `ARIMA(1,0,0)` + *level shifts* | 34.8 | 42.6 | 9.5% |
| **M3. ETS con estacionalidad** | `ETS(A,N,A)` | 49.7 | 54.0 | 14.5% |
| **M1. Ingenuo estacional** *(Baseline)* | Mismo mes del año anterior | 53.5 | 58.6 | 15.2% |
| **M7. SARIMA clásico** | `ARIMA(0,1,1)(0,1,1)[12]` | 74.4 | 77.2 | 21.6% |

### ¿Por qué se seleccionó el modelo M6?
* Empató en el menor error absoluto medio (**21.7 accidentes/mes**, menos de la mitad del *baseline* ingenuo) y logró el menor **MAPE (6.0%)**.
* Captura las variaciones entre meses (a diferencia del `ETS(A,N,N)`, que proyecta una línea plana de ~367 accidentes/mes).
* Presenta intervalos de confianza al 95% mucho más acotados (`~210–455` vs. `110–624` en ETS), haciéndolo más útil para planeación operativa.

---

## 📅 Pronóstico Mensual para 2026

Reentrenado con la serie completa (`2015–2025`), el modelo **M6** estima **~3,980 accidentes en 2026** (cifra cercana a los `4,065` de 2025), con picos en **octubre (356)** y **mayo (350)** y mínimos en **enero (305)** y **agosto (307)**:

| Mes | Pronóstico 2026 | Mes | Pronóstico 2026 |
| :--- | :---: | :--- | :---: |
| **Enero** | 305 | **Julio** | 328 |
| **Febrero** | 341 | **Agosto** | 307 |
| **Marzo** | 338 | **Septiembre** | 341 |
| **Abril** | 337 | **Octubre** | **356** |
| **Mayo** | **350** | **Noviembre** | 327 |
| **Junio** | 332 | **Diciembre** | 318 |

> ⚠️ **Supuesto clave y limitaciones:** El pronóstico asume que los criterios de registro del INEGI se mantienen constantes. Los datos reflejan únicamente accidentes reportados (posible subregistro) y la ventana de prueba se limitó a 6 meses debido al cambio de nivel iniciado en julio de 2024.

---

## 🚀 Reproducibilidad y Actualización Anual

El proyecto está estructurado siguiendo la plantilla **TDSP** en RStudio. Para actualizar el observatorio cuando el INEGI publique un nuevo año de datos:

1. Descargar las tablas actualizadas de Xalapa desde la consulta interactiva **ATUS del INEGI**.
2. Colocar los archivos en `datos/crudos/` y actualizar el año final en los scripts.
3. Ejecutar secuencialmente:
   * `fase2_comprension_datos.R` — Limpieza, validación de calidad y generación de insumos exploratorios.
   * `fase3_modelado.R` — Comparativa de los 7 modelos, selección del SARIMA y exportación de `pronostico_2026.csv`.

---

## 📚 Referencias

* **INEGI. (2026).** *Accidentes de tránsito terrestre en zonas urbanas y suburbanas (ATUS): consulta interactiva de datos*. [https://www.inegi.org.mx/sistemas/olap/proyectos/bd/continuas/transporte/accidentes.asp](https://www.inegi.org.mx/sistemas/olap/proyectos/bd/continuas/transporte/accidentes.asp)
* **Microsoft. (s. f.).** *What is the Team Data Science Process?* Microsoft Learn. [https://learn.microsoft.com/en-gb/azure/architecture/data-science-process/overview](https://learn.microsoft.com/en-gb/azure/architecture/data-science-process/overview)
* **Microsoft Azure. (s. f.).** *Azure-TDSP-ProjectTemplate*. GitHub. [https://github.com/Azure/Azure-TDSP-ProjectTemplate](https://github.com/Azure/Azure-TDSP-ProjectTemplate)

---

## 👥 Autoras y Créditos Académicos

* **Vanessa Guadalupe Méndez Lara** — *Autora*
* **Vanessa Lizeth Rivera Baez** — *Autora*
* **Asesoría académica:** Lorena López Lozada
* **Institución:** Universidad Veracruzana — Facultad de Estadística e Informática (Región Xalapa)
* **Programa:** Licenciatura en Ingeniería en Ciencia de Datos · *Metodología de la Investigación* (Octubre de 2026)

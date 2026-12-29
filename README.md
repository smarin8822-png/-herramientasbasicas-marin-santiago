# -herramientasbasicas-marin-santiago

# Análisis Exploratorio de la Siniestralidad Vial en Nueva York (2020) | UTN

**Autor:** Santiago Francisco Marin Berenguer — Ingeniero Civil  
**Curso:** Herramientas básicas para el Análisis de Datos (Centro de e-Learning UTN.BA)  
**Cohorte:** 2026  

---

## Descripción del proyecto
Proyecto final integrador del curso **Herramientas básicas para el Análisis de Datos**, dictado por el Centro de e-Learning de la Universidad Tecnológica Nacional ([UTN.BA](https://sceu.frba.utn.edu.ar/)). Analiza los siniestros viales registrados en Nueva York en 2020 para responder: *¿cómo han evolucionado los siniestros viales en Nueva York y qué factores espaciales, temporales y humanos representan el mayor riesgo para los usuarios vulnerables?*

Combina procesamiento en Python ([Google Colab — TF-UTN.ipynb](https://colab.research.google.com/drive/1NolcyyiFf1w64b4znR2nmviBQqOGZMfo?usp=sharing)) con un tablero interactivo en Power BI.

## Objetivos
* Evaluar evolución temporal, severidad y tasa de letalidad.
* Medir la exposición de usuarios vulnerables (peatones y ciclistas) frente a automovilistas.
* Analizar infraestructura vial, factores humanos, franja horaria, día de la semana y *hotspots*.
* Comunicar resultados mediante visualizaciones en Python y Power BI.

## Herramientas utilizadas
* **[Python](https://www.python.org/):** limpieza, ingeniería de variables y análisis exploratorio.
* **[pandas](https://pandas.pydata.org/) y [NumPy](https://numpy.org/):** transformación, detección de atípicos y KPIs.
* **[Matplotlib](https://matplotlib.org/) y [Seaborn](https://seaborn.org/):** gráficos estadísticos y dispersión.
* **[Google Colab](https://colab.research.google.com/):** ejecución del notebook (`TF-UTN.ipynb`).
* **[Microsoft Power BI](https://powerbi.microsoft.com/):** indicadores y segmentadores dinámicos.
* **[GitHub](https://github.com/):** control de versiones y documentación.

## Fuentes de datos
Conjunto **`NYC_Accidents.csv`**, basado en [NYC Open Data — Motor Vehicle Collisions - Crashes](https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95). Parte de **74.881 registros y 29 variables** (**74.852 filas** tras depuración), con variables temporales (`CRASH DATE`, `CRASH TIME`), espaciales (`BOROUGH`, `LATITUDE`, `LONGITUDE`, calles), víctimas y factores/vehículos (`CONTRIBUTING FACTOR VEHICLE 1-5`, `VEHICLE TYPE CODE 1-5`).

## Metodología
1. **Preparación y limpieza:** eliminación de duplicados, descarte de columnas con alta nulidad (`LOCATION`, `COLLISION_ID`, factores/vehículos 3–5), fechas `datetime64`, normalización de texto, `0.0` → `NaN` en coordenadas y revisión IQR conservando eventos severos.
2. **KPIs y visualizaciones en Colab:** variables derivadas (`DAY_OF_WEEK`, `TIPO_INFRAESTRUCTURA`, `SEVERITY_SCORE`) y 5 bloques de indicadores (evolución mensual, Top 15 *hotspots*, causas, horarios y agresividad vehicular).
3. **Dashboard en Power BI:** tablero sobre `NYC_Accidents_With_KPI_Fields.csv` con filtros por distrito, día de la semana y tipo de infraestructura.

## Alcance y limitaciones
Cobertura condicionada por nulos en `BOROUGH` y coordenadas; `UNSPECIFIED` se excluye en rankings de causas, y el cruce por `DAY_OF_WEEK` queda para validar en Power BI. Estudio académico descriptivo; no sustituye auditorías viales ni inferencia causal.


## Resultados destacados
* **Severidad y usuarios vulnerables:** Sobre **74.852 siniestros depurados**, se registraron **144 fallecidos**. Entre los lesionados, los automovilistas reúnen el **73,1 %**, mientras que los usuarios vulnerables suman el **26,9 %** (**14,9 % peatones** y **11,9 % ciclistas**).
* **Infraestructura:** Las **intersecciones** (`CROSS STREET NAME`) superan los **35.000 siniestros**, concentrando el mayor riesgo por convergencia de trayectorias frente a avenidas rectas.
* **Factor humano y horario:** La distracción al volante predomina todo el día (pico a las **12:00 h**), mientras que los choques por alcance y falta de cesión de paso repuntan entre las **15:00 y 17:00 h**.
* **Distribución espacial:** **Brooklyn** y **Manhattan** encabezan la densidad de *hotspots* urbanos, junto a corredores viales clave de **Queens** y el **Bronx**.

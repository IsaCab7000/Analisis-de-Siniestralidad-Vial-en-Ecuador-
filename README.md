# 🚦 Análisis de la Seguridad Vial en Ecuador (2021–2024)
Análisis exploratorio de más de **85 mil siniestros de tránsito** para entender **dónde, cuándo y por qué** ocurren los más graves. Desarrollado para el concurso **PyWeekend 2025 (Data Masters)**.

<!-- Pega aquí 1 o 2 capturas: el mapa por cantón y el mapa de calor día/hora -->
Previsualización
![Mapa de víctimas por horas y días de la semana](images/horas_siniestras.png)
Este el primer proyecto de análisis de datos que realicé 🥹


## 🎯 Preguntas que responde

1. ¿Qué cantones concentran más víctimas?
2. ¿En qué días y franjas horarias mueren más personas?
3. ¿Qué causas generan más víctimas y cómo cambian por año?
4. ¿Qué proporción de siniestros ocurre en zona urbana y rural?

## 🔎 Hallazgos principales

- **Magnitud:** entre 2021 y 2024 se analizaron **85,305 siniestros** con **9,008 fallecidos**. Los fallecidos pasaron de 2,131 en 2021 a 2,302 en 2024, con un máximo de 2,373 en 2023.
- **Causas:** tres causas concentran cerca del 79 % de las víctimas: *impericia e imprudencia del conductor* (≈40 %), *no respetar las señales de tránsito* (≈24 %) y *exceso de velocidad* (≈16 %).
- **Geografía:** Guayaquil encabeza las víctimas, con 19,692 en el periodo (≈24 % del total con cantón identificado).
- **Tiempo:** el domingo es el día con más fallecidos (2,238).
- **Zona:** el 64 % de los siniestros ocurre en zona urbana y el 36 % en zona rural.

## 🛠️ Proceso

1. **Carga e integración:** unión de los registros de 4 años (2021–2024) en un solo conjunto.
2. **Limpieza:** reemplazo de los códigos por sus descripciones (causa, clase, día, hora, mes, zona, provincia y cantón) usando los catálogos del concurso.
3. **Corrección de datos:** coordenadas faltantes de cantones completadas con geocodificación (`geopy`).
4. **Visualización:** mapa coroplético por cantón, mapa de calor día/hora, gráficos de causas por año y distribución por zona (`Plotly`).

## 🧰 Lenguajes y librerías
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly%20Express-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![GeoJSON](https://img.shields.io/badge/GeoJSON-2E8B57?style=for-the-badge)
![geopy](https://img.shields.io/badge/geopy-3776AB?style=for-the-badge&logo=python&logoColor=white)

## ▶️ Cómo ejecutarlo

1. Abre el notebook en Google Colab.
2. Sube los archivos de datos al entorno (ver sección siguiente).
3. Ejecuta las celdas en orden.

## 📂 Datos

Los datos fueron **proporcionados por la organización del concurso PyWeekend 2025** y no se incluyen en este repositorio. El notebook espera estos archivos:

- `2021.zip` (con los datos de 2021 y los catálogos)
- `datos_siniestros_transito_2022.csv`, `..._2023.csv`, `..._2024.csv`
- `cantons.geojson` (polígonos de los cantones)

```
.
├── ANALISIS_DE_SEGURIDAD_VIAL.ipynb
├── docs/
├── images/
├── LICENSE
└── README.md
```

## ⚠️ Limitaciones y próximos pasos

- El mapa y los rankings usan **totales de víctimas**, por lo que las ciudades más grandes destacan por su volumen. Como mejora, se podría calcular una **tasa de letalidad** (fallecidos por cada 100 siniestros) y normalizar por población.
- Solo considera siniestros reportados.
- Siguiente paso: modelar la severidad de los siniestros con machine learning.

## 📄 Licencia

© 2026 Isaías Cabanilla Todos los derechos reservados. El código se publica solo para visualización y evaluación.
Los datos pertenecen a sus fuentes originales y fueron proporcionados por la organización de PyWeekend 2025; no se incluyen aquí.
## 👤 Autor

**Isaías Cabanilla** · [LinkedIn](https://www.linkedin.com/in/isaias-cabanilla/) · [GitHub](https://github.com/IsaCab7000)

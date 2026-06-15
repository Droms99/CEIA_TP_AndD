# TP Final - Análisis de Datos (B1)

**Grupo 9** — Martín Birman, Gonzalo Castro

## Resumen

Predecimos la recaudación (`revenue`) de películas a partir de datos de TMDB, usando solo variables disponibles antes del estreno. Es un problema de **regresión**

## Contenido del notebook (`tp_final.ipynb`)

- Exploración inicial y distribuciones del dataset completo.
- Diagnóstico de errores, outliers y faltantes (MCAR/MAR/MNAR) y curación del dataset.
- Análisis bivariado y multivariado contra `revenue` (correlaciones, Cramér's V / Eta² para categóricas).
- Feature engineering (transformaciones log, encoding cíclico de mes, discretización de época) y preprocesamiento (escalado, one-hot, multi-label).
- Reducción de dimensionalidad con PCA y comparación de un modelo lineal sobre features completas vs. componentes PCA.

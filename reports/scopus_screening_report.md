# Informe de cribado — Scopus

Fecha: 22 Oct 2025

Este informe resume el cribado inicial del archivo `bibs/scopus.bib` contra los criterios de inclusión/exclusión proporcionados. Se evaluaron las entradas exportadas de Scopus y se anotaron decisiones de inclusión iniciales (cribado de título/abstract). El objetivo fue identificar estudios que traten conjuntos de datos estructurados y de alta dimensionalidad (>50 variables), que describan técnicas de preprocesamiento y apliquen modelos híbridos (ML/DL/ensemble) con métricas de rendimiento cuantitativas, publicados entre 2020 y 2025.

## Resultados principales

- Total de entradas analizadas: 170+ (extracto del archivo .bib).
- Artículos incluidos para revisión completa (cribado positivo):
  - `Gao2025` — Predicting financial distress in high-dimensional imbalanced datasets: FinMHSPE (AUC 0.9574).
  - `Chen2025` — Decoding ancestry-specific genetic risk (SNPs, AUCs reportadas).
  - `Palanisamy2025` — IoT-based healthcare hybrid framework (114 features retenidas).
  - `He2025` — Hybrid DL for SLE epitope prediction (AUC, F1).
  - `Khorshidi2025` — Semantic-Preserving Feature Partitioning for MEL (multi-view ensemble).
  - `Abdussamad2025` — HSSAE for Type 2 diabetes prediction (hybrid autoencoder + ML).
  - `Maruotto2025` — Ensemble FS in healthcare datasets (aplicable).
  - `Kotlarz2025` — Feature selection for ultra-high-dimensional genomic data.
  - `Zhao2025` — TreeEM for cancer subtype classification (MRMR + ensembles).
  - `Salehiyan2025` — Transformer–GAN–AE for intrusion detection in IIoT (hybrid).
  - `Al-Ezzi2025150` — Hybrid MSSA + CNN for electricity load forecasting.
  - `Li2025 (Technologies)` — Interpretable spatiotemporal fusion with attention for load forecasting.
  - `Zou2025` — Level-wise feature-guided cascading ensembles for credit scoring.
  - `Jogani2025` — scaLR for single-cell analysis (high-dim scRNA-seq).
  - `Bougoffa2025` — Hybrid DL for PV fault diagnosis (SSAE + MLP).
  - `Taşçi2025` — GLIO-Select: proteomic/metabolomic high-dim data.

- Artículos excluidos por motivos frecuentes: imagenes/texto no estructurado, estudios con <50 variables reportadas, revisiones sistemáticas o metodológicas sin aplicación empírica, dominios ultra-especializados sin transferibilidad clara, y trabajos centrados solo en métodos de selección de características sin uso de modelos híbridos.

## Calidad y notas

Se aplicó la checklist de calidad (6 ítems). Se asignó un puntaje aproximado a partir del título y el abstract. El corte para incluir en la revisión completa fue score >= 3.0. Artículos que requieren acceso al texto completo para confirmar variables y detalles de preprocesamiento están marcados como "requiere texto completo".

## Siguientes pasos recomendados

1. Descargar/abrir PDFs (texto completo) de los artículos marcados como "Incluido" para: confirmar el número de variables, detalles de preprocesamiento (más allá de normalización/imputación simple), evidencia de modelos híbridos, métricas reportadas y detalles de eficiencia computacional.
2. Extraer tablas estandarizadas: dataset origen, n_vars, tipo de variables, técnicas de preprocesamiento, modelos híbridos, métricas y tiempos/recursos.
3. Calcular puntajes finales usando checklist con lectura completa.
4. Repetir proceso para `science_direct.bib` y `web_of_science.bib`.

---

Informe generado automáticamente a partir del cribado del archivo `bibs/scopus.bib`. Para proceder con la revisión completa necesitaré acceso a los PDFs o enlaces con texto completo (si no están en el repositorio, puedo ayudar a listarlos y generar solicitudes de acceso).

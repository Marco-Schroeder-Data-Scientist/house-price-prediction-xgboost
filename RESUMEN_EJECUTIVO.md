# Resumen Ejecutivo – Predicción de Precios de Viviendas (Ames Housing)

**Objetivo del proyecto**  
Construir un modelo de regresión capaz de predecir el precio de venta de viviendas con alta precisión utilizando características descriptivas, para apoyar decisiones de tasación, inversión y negociación inmobiliaria.

**Principales hallazgos y resultados**

1. **Preparación de datos**
   - Dataset inicial: 1,460 filas × 81 columnas
   - Limpieza completa: 0 valores nulos tras imputación estratégica (None para ausencias estructurales, mediana por barrio para LotFrontage, moda para Electrical)
   - Optimización de memoria: conversión a int8/int16/float32/category → ejecución total <15 segundos
   - Transformación logarítmica obligatoria de SalePrice (skew +1.88, curtosis alta) → errores relativos en lugar de absolutos

2. **Ingeniería de características**
   - Features derivadas más potentes:
     - **TotalSF** (superficie total efectiva) → correlación 0.773 (supera GrLivArea 0.709)
     - **TotalBath** → 0.632
     - **Age** (antigüedad) → -0.523
     - **RemodAge** (años desde remodelación) → -0.509
   - Variables binarias (HasGarage, HasBasement) aportan marginalmente pero se mantienen

3. **Evolución del modelado**
   - Baseline (Random Forest solo numéricas) → RMSE log test 0.161 → R² 0.861 → error aprox. $26k–$29k
   - RF + categóricas (Neighborhood, calidades ordinales, etc.) → RMSE 0.150 → R² 0.880 → error ~$24k
   - **XGBoost final** → RMSE log test **0.13753** → R² **0.8986** → error relativo **~13.8%** → error aprox. **$22,400 (mediana) / $24,900 (media)**

4. **Métricas detalladas finales (XGBoost)**
   - RMSE log: 0.13753
   - MAE log: 0.09077 (~9.1% error medio relativo)
   - MAPE log: 0.76%
   - Cross-validation (5 folds) confirma robustez: error consistente ~15%
   - Residuales: sin patrones sistemáticos → dispersión controlada → modelo sin bias evidente

5. **Variables más influyentes**
   - **OverallQual** (~46% importancia en RF)
   - **TotalSF** (~33%)
   - Neighborhood y calidades ordinales (ExterQual, KitchenQual) aportan valor significativo

**Conclusiones de negocio**
- El modelo actual predice precios con un error medio aproximado de **~$15k–$16k** (MAE) y **~$22k–$25k** en casos extremos (RMSE) → precisión útil para tasaciones rápidas y detección de oportunidades.
- Calidad general + tamaño efectivo total explican ~80% del valor percibido.
- Ubicación (Neighborhood) y estado de conservación/remodelación siguen siendo factores críticos.
- La transformación logarítmica fue clave para manejar asimetría y extremos → errores porcentuales más lógicos en inmobiliaria.

**Valor entregado**
Un modelo robusto, interpretable y rápido (<15 segundos ejecución completa) que puede servir como base para herramientas de valoración automática en el sector inmobiliario.

**Próximos pasos sugeridos**
- Tuning avanzado + ensemble
- API / dashboard interactivo
- Incorporación de datos macroeconómicos o geográficos
- Validación con datos reales nuevos

Proyecto finalizado – listo para iterar o implementar. 🚀
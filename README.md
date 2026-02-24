# Predicción de Precios de Viviendas - Ames Housing Dataset

## Planteamiento del Problema de Negocio

En el mercado inmobiliario actual, tanto **agencias inmobiliarias**, **inversionistas**, **compradores** como **vendedores** enfrentan un desafío clave: **determinar con precisión el valor real de una vivienda** en un mercado heterogéneo y con múltiples variables que influyen en el precio.

Los métodos tradicionales de tasación (comparables manuales, tasadores certificados) son:
- Lentos (días o semanas)
- Subjetivos
- Costosos
- Sensibles a errores humanos o falta de datos comparables recientes

**Objetivo de negocio**:
Desarrollar un **modelo predictivo automatizado** que estime el precio de venta de una vivienda con un error relativo aproximado del 13–15% (equivalente a ~$22,000–$25,000 USD en precios típicos de la zona), utilizando solo características descriptivas de la propiedad (tamaño, calidad, antigüedad, ubicación, acabados, etc.).

**Beneficios esperados**:
- Tasaciones rápidas y objetivas (segundos en lugar de días)
- Detección temprana de oportunidades de compra/venta (propiedades sub/sobrevaloradas)
- Apoyo a agentes inmobiliarios en negociación y fijación de precios
- Reducción de riesgo para inversionistas al estimar retornos esperados
- Herramienta escalable para análisis de mercado masivo

**Dataset utilizado**: Ames Housing Dataset (Kaggle) – 1,460 viviendas residenciales con 79 variables explicativas + precio de venta real.

**Alcance del proyecto**:
- Análisis exploratorio completo
- Limpieza y transformación de datos
- Ingeniería de características
- Modelado predictivo (Random Forest → XGBoost)
- Evaluación robusta (cross-validation, residuales)
- Interpretación de resultados en términos de negocio

**Próximos pasos potenciales**:
- Integración en API o dashboard (Streamlit/FastAPI)
- Incorporación de datos externos (tasas de interés, inflación, tendencias de barrio)
- Monitoreo continuo y reentrenamiento con nuevas ventas

¡Bienvenido al análisis completo!
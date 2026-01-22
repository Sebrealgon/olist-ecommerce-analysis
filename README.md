# 📊 Sistema de Análisis E-commerce (Olist Brasil)

## 📝 Descripción del Proyecto
Este proyecto analiza el comportamiento de compra y la rentabilidad de la tienda online **Olist**, el marketplace más grande de Brasil. El objetivo es transformar datos crudos en insights estratégicos para mejorar la retención de clientes y optimizar las categorías de productos.

## 🛠️ Fase 1: Exploración y Limpieza (Data Wrangling)
En esta etapa, me enfoqué en asegurar la **calidad y confiabilidad** de los datos antes del análisis de negocio.

### Actividades Realizadas:
- **Estandarización de Tipos:** Conversión de columnas de texto a formato `datetime` para análisis temporales precisos.
- **Tratamiento de Nulos:** Identificación de nulos en fechas de entrega, determinando que corresponden a pedidos en tránsito o cancelados (evitando la pérdida innecesaria de datos).
- **Traducción de Categorías:** Mapeo de categorías de productos del portugués al inglés para facilitar la interpretación.
- **Análisis de Outliers:** Aplicación del método **IQR (Interquartile Range)** para identificar productos con precios atípicos.

### Hallazgos de Calidad:
- **Ventas Premium:** Se detectó un límite superior de precio de aprox. $350. Los registros por encima de este valor representan ventas de categorías como "Watches" y "Musical Instruments", que requieren un análisis segmentado.
- **Salud del Dataset:** Tras la limpieza, contamos con un dataset maestro de más de 100,000 registros listos para el cálculo de KPIs.

## 🧰 Stack Técnico
- **Lenguaje:** Python 3.x
- **Librerías:** Pandas, NumPy, Matplotlib, Seaborn
- **Entorno:** Jupyter Notebook / Anaconda

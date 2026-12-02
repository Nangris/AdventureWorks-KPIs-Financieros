# Desempeño financiero de Adventure Works con SQL

**Pregunta de negocio:** ¿cuánto gana la empresa en cada país y qué tan rentable es cada mercado si se considera el gasto en marketing?

## Datos
Base de datos relacional de Adventure Works: ventas, productos, territorios y campañas de marketing. Periodo: 2017 · 6 países (Estados Unidos, Australia, Reino Unido, Alemania, Francia y Canadá).

## Herramientas
SQL (uniones de tablas, funciones de agregación, limpieza de nulos y validación) · Google Sheets para el resumen ejecutivo

## KPIs calculados por país
- Ingresos, costos y costo de campañas
- **Beneficio bruto** = ingresos − costos
- **Margen** = beneficio bruto ÷ ingresos
- **ROI** = beneficio bruto ÷ inversión en campañas

Resultados en `datos/kpis_por_pais_2017.csv`. En total, las ventas sumaron $9.78 M, el beneficio bruto $4.19 M y la inversión en campañas $12.67 M.

## Hallazgos
1. **Estados Unidos es el mercado más rentable:** aporta el 34% de los ingresos ($3.35 M), el mayor beneficio bruto ($1.45 M) y el ROI más alto (75.75%), con una de las inversiones en campañas más bajas.
2. **El margen es casi igual en todos los países** (de 41.75% a 44.76%), así que la rentabilidad depende del volumen de ventas y del gasto en marketing. Canadá tiene el mejor margen pero el peor ROI (17.43%).
3. **La inversión no corresponde al tamaño de cada mercado:** Reino Unido, Alemania y Francia reciben el 53% del presupuesto y generan solo el 33% de los ingresos. Ningún país recupera su inversión en campañas (ROI menor a 100%).

## Recomendaciones
1. Reasignar el presupuesto por etapas hacia Estados Unidos y Australia, que generan el 60% de los ingresos con el 32% del presupuesto.
2. Antes de definir el presupuesto 2018, confirmar que ventas y campañas cubran el mismo periodo, y fijar como regla que la inversión de cada país no supere su beneficio bruto esperado.

## Reflexión: margen vs. ROI
El margen mide la eficiencia de las ventas; el ROI, la eficiencia del marketing. Si el gasto en campañas subiera 50% con las mismas ventas, el ROI total bajaría de 33.1% a 22.1%.

---
Proyecto del Bootcamp de Análisis de Datos de TripleTen · Autora: Nancy García Ortega

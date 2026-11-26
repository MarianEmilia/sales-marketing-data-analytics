

# Trabajo Práctico Integrador (TPI) — Data Analytics: Sales & Marketing Data Analytics

Proyecto final integrador de análisis de datos enfocado en el desempeño comercial, comportamiento de clientes y efectividad de campañas de marketing. El trabajo abarca desde la limpieza y preparación de múltiples fuentes de datos hasta el análisis exploratorio (EDA), consolidación de métricas por producto y presentación ejecutiva de hallazgos, desarrollado en Google Colab como entrega final de un curso de Data Analytics con Python de la Agencia de Habilidades para el Futuro (Certificación de 80 horas reloj).

## 📁 Estructura del Repositorio

```text
sales-marketing-data-analytics/
├── data/
│   ├── clientes.csv                                    # Base de datos demográfica y perfil de clientes
│   ├── marketing.csv                                   # Registros de campañas, canales e inversión publicitaria
│   └── ventas.csv                                      # Transacciones históricas y detalle de operaciones
├── Pre_entrega_DAPY.ipynb                              # Notebook principal con limpieza, análisis exploratorio y visualizaciones
├── resumen_consolidado_productos.csv                   # Dataset procesado con métricas consolidadas por producto
├── Presentacion_Final_DAPY_Mariana_Mazzoccoli.pdf      # Presentación ejecutiva de resultados
├── .gitignore                                          # Exclusión de archivos
└── README.md                                           # Documentación del proyecto
```

## Objetivos del proyecto

- Integración y Calidad de Datos: Unificar los registros de ventas, clientes y campañas de marketing, resolviendo valores faltantes, duplicados e inconsistencias de formato.

- Análisis Exploratorio y Estadístico (EDA): Evaluar distribuciones de ingresos, ticket promedio, estacionalidad de ventas y segmentación de clientes.

- Desempeño por Producto y Canal: Identificar los productos de mayor rentabilidad y medir el impacto de las acciones de marketing sobre la conversión y el volumen comercial.

- Diseño de visualizaciones estáticas (Matplotlib y Seaborn) y un panel interactivo (Plotly).

- Comunicación Ejecutiva: Sintetizar los hallazgos clave y recomendaciones estratégicas en una presentación orientada a la toma de decisiones.

## Tecnologías y Herramientas

- Lenguaje: Python 3

- Manipulación y Análisis de Datos: Pandas, NumPy

- Visualización de Datos: Matplotlib, Seaborn, Plotly

- Entorno de Desarrollo: Google Colaboratory / Jupyter Notebook (.ipynb)

## Metodología por etapas

- Carga y exploración inicial: lectura de ventas.csv, clientes.csv y marketing.csv desde data/, inspección de estructura, tipos de datos y resumen estadístico inicial, detección de valores faltantes y diagnóstico de filas duplicadas.

- Limpieza y transformación: depuración de duplicados sobre ventas (df_ventas_temp) con evaluación de su impacto en la facturación mensual, tratamiento de registros faltantes (NaN), conversión de fecha_venta a formato fecha y de precio a numérico (float), cálculo de ingreso_total, agregaciones por categoría y mes, y definición de variables derivadas como ingreso_mensual y alto_rendimiento.

- Análisis estadístico y EDA: cálculo de medidas de tendencia central y dispersión (precio, cantidad e ingreso_total), análisis de distribución y estacionalidad mensual, evaluación del comportamiento por categoría y rendimiento de productos, y cálculo de correlaciones (Pearson y Spearman) entre variables numéricas.

- Visualización exploratoria: generación de gráficos estadísticos y exploratorios en el notebook (como distribuciones, boxplots y evolución/agrupaciones) para respaldar el análisis descriptivo.

## Principales hallazgos

* **Facturación anual neta:** **$1.467.093,52** sin duplicados (frente a **$1.483.042,93** antes de depurar), con un ingreso promedio por transacción de **$489,36** (mediana de **$418,07**).
* **Estacionalidad mensual:** mayor dinamismo entre enero y mayo, alcanzando su pico en **mayo ($143.727,25)** y su mínimo en **junio ($108.480,17)**, con un segundo semestre más estable.
* **Categorías y productos:** distribución equilibrada entre **Electrodomésticos ($505.299,63; 34,4 %)**, **Electrónica ($482.577,80; 32,9 %)** y **Decoración ($479.216,09; 32,7 %)**. A nivel individual lidera **Lámpara de mesa ($82.276,38)** y cierra **Candelabro ($11.128,80)**.
* **Correlación:** no existe correlación lineal entre `precio` y `cantidad` ($r \approx -0,002$), mientras que el `ingreso_total` presenta asimetría positiva impulsada principalmente por el volumen de unidades vendidas.

## Limitaciones y próximos pasos

* Al no contar con costos unitarios ni márgenes en los archivos base, el ratio ingreso/inversión de marketing es orientativo y no equivale a rentabilidad neta.
* Incorporar un identificador de cliente en futuras versiones de `ventas.csv` permitiría cruzar compras con `clientes.csv` y profundizar la segmentación.

## Autor

**Mariana E. Mazzoccoli**


#  Dashboard de Ventas – Superstore Sales Analysis

Proyecto de análisis de datos end-to-end que cubre desde la extracción y limpieza de datos hasta la visualización en un dashboard interactivo de Business Intelligence.

---

##  Objetivo

Analizar el comportamiento de ventas, ganancias y logística de una tienda retail estadounidense durante el período 2014–2017, identificando tendencias, categorías más rentables y patrones geográficos de venta.

---

##  Tecnologías utilizadas

| Herramienta | Uso |
|-------------|-----|
| Python 3 | Limpieza y transformación de datos |
| Pandas | Manipulación del dataset |
| MySQL | Almacenamiento y modelamiento relacional |
| SQLAlchemy + PyMySQL | Conexión Python–MySQL |
| Power BI Desktop | Visualización y dashboard interactivo |

---

##  Estructura del proyecto

```
dashboard-ventas/
├── data/
│   └── Sample - Superstore.csv     # Dataset original
├── etl_superstore.py               # Script ETL completo
├── Dashboard_Superstore.pbix       # Dashboard Power BI
└── README.md
```

---

##  Pipeline ETL

El script `etl_superstore.py` realiza las siguientes etapas:

**1. Extracción**
- Carga del CSV con 9.994 registros y 21 columnas

**2. Transformación**
- Renombrado de columnas a snake_case
- Conversión de fechas a tipo datetime
- Creación de columnas derivadas: `order_year`, `order_month`, `days_to_ship`, `profit_margin`
- Redondeo y normalización de columnas numéricas

**3. Carga**
- Inserción de 9.994 registros en tabla `ventas` en MySQL
- Creación de 5 vistas SQL optimizadas para Power BI:
  - `vista_ventas_por_anio`
  - `vista_ventas_por_categoria`
  - `vista_ventas_por_region`
  - `vista_ventas_mensuales`
  - `vista_top_productos`

---

##  Dashboard – Páginas y visualizaciones

### 1. Resumen General
- KPIs principales: Ventas totales, Ganancia total, Total de órdenes, Margen promedio
- Ventas por año (barras verticales)
- Ventas por segmento de cliente (dona)
- Ganancia por categoría (barras horizontales)

### 2. Ventas por Categoría
- Ventas y ganancia por subcategoría (barras agrupadas)
- Descuento promedio por categoría (barras horizontales)
- Distribución de ventas por categoría (Treemap)

### 3. Ventas por Región
- Ventas por región (barras verticales)
- Ganancia por región (dona)
- Mapa de ventas por estado con burbujas proporcionales

### 4. Tendencia Temporal
- Tendencia de ventas mensual por año (líneas)
- Tiempo promedio de envío por modalidad (barras horizontales)

---

##  Principales hallazgos

- Las ventas crecieron de forma sostenida entre 2014 y 2017
- **Technology** es la categoría más rentable; **Furniture** genera el menor margen de ganancia
- La región **West** lidera en volumen de ventas; **West** también encabeza en rentabilidad
- El segmento **Consumer** concentra el 50.5% de las ventas totales
- **Standard Class** es el modo de envío más utilizado, con un promedio de 5 días de despacho
- Varias subcategorías de Furniture presentan ganancia negativa, posiblemente por altos descuentos

---

##  Cómo ejecutar el proyecto

### Requisitos
```bash
py -m pip install pandas sqlalchemy pymysql
```

### Configuración
Edita las líneas de configuración en `etl_superstore.py`:
```python
CSV_PATH = "ruta/al/archivo/Sample - Superstore.csv"
DB_USER  = "tu_usuario"
DB_PASS  = "tu_contraseña"
DB_HOST  = "localhost"
DB_NAME  = "superstore"
```

### Ejecución
```bash
py etl_superstore.py
```

Luego abre `Dashboard_Superstore.pbix` en Power BI Desktop y actualiza la conexión a tu instancia de MySQL.

---

##  Autor

**Diego Herrera Vera**  
Ingeniero en Informática – Duoc UC  
[LinkedIn](https://www.linkedin.com/in/diego-herrera-vera-9ab01a3b6/) · [GitHub](https://github.com/diegoeherrerav)

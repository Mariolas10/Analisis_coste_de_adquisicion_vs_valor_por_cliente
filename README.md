# Analisis_coste_de_adquisicion_vs_valor_por_cliente

## 🧩 Descripción del Proyecto
Este proyecto forma parte de las prácticas en el departamento de analítica de **Showz**, una empresa dedicada a la venta de entradas para eventos.  
El objetivo principal es **optimizar los gastos de marketing** mediante el análisis del comportamiento de los usuarios, las conversiones, y la rentabilidad de las fuentes de adquisición.

Para ello se analizaron los registros del servidor, los pedidos realizados y las estadísticas de gastos publicitarios desde **enero de 2017 hasta diciembre de 2018**.

---

## 🎯 Objetivos del Análisis

1. **Entender el uso del servicio:**
   - Frecuencia y volumen de visitas.
   - Duración media de sesiones.
   - Tasa de retorno de usuarios.

2. **Analizar el comportamiento de compra:**
   - Tiempo entre el registro y la primera compra.
   - Número y valor de pedidos.
   - Cálculo del **LTV (Lifetime Value)**.

3. **Evaluar la eficiencia del marketing:**
   - Gastos totales y por fuente de adquisición.
   - **CAC (Costo de Adquisición de Cliente)**.
   - **ROMI (Retorno de la Inversión en Marketing)**.

---

## 🧠 Métricas Clave

| Métrica | Descripción |
|----------|--------------|
| **DAU / WAU / MAU** | Usuarios activos diarios, semanales y mensuales |
| **Sessions per User** | Promedio de sesiones por usuario |
| **Session Duration** | Duración promedio de cada sesión |
| **Conversion Delay** | Días entre registro y primera compra |
| **AOV (Average Order Value)** | Valor promedio de pedido |
| **LTV (Lifetime Value)** | Ingreso total generado por usuario |
| **CAC (Customer Acquisition Cost)** | Costo promedio por usuario adquirido |
| **ROMI** | Retorno de la inversión de marketing por fuente |

---

## 🧰 Datos Utilizados

| Archivo | Descripción | Ruta |
|----------|--------------|------|
| `visits_log_us.csv` | Datos de visitas al sitio (sesiones, usuarios, fuentes, dispositivos) | `/datasets/visits_log_us.csv` |
| `orders_log_us.csv` | Información sobre pedidos realizados | `/datasets/orders_log_us.csv` |
| `costs_us.csv` | Gastos de marketing por canal y fecha | `/datasets/costs_us.csv` |

---

## ⚙️ Proceso del Proyecto

### Paso 1: Preparación de Datos
- Carga de los datasets.
- Limpieza, conversión de tipos y optimización de memoria.
- Validación de duplicados y valores nulos.

### Paso 2: Análisis de Comportamiento del Usuario
- Cálculo de usuarios activos (DAU, WAU, MAU).
- Sesiones por usuario y duración media.
- Análisis de retención y frecuencia de regreso.

### Paso 3: Análisis de Ventas
- Identificación de la fecha de primera compra.
- Cálculo de conversiones por cohorte.
- Evaluación del tamaño promedio de pedido y del LTV.

### Paso 4: Análisis de Marketing
- Evaluación de gastos por canal.
- Cálculo del CAC y ROMI.
- Comparación de rentabilidad entre fuentes de tráfico y dispositivos.

### Paso 5: Visualización y Conclusiones
- Gráficos de tendencias temporales y comparativas por fuente.
- Análisis de la relación entre inversión y retorno.
- Recomendaciones estratégicas para optimizar presupuesto de marketing.

---

## 📊 Herramientas Utilizadas

- **Python** (pandas, numpy, matplotlib, seaborn)
- **Jupyter Notebook**
- **Cohort Analysis**
- **KPI & Marketing Metrics**
- **Data Visualization**

---

## 📈 Resultados Esperados
- Identificación de canales de adquisición más rentables.
- Determinación del punto de equilibrio entre **CAC** y **LTV**.
- Propuesta de optimización de la inversión publicitaria.

---

## 👤 Autor
**Mariolas**  
Proyecto realizado para el curso de **TripleTen — Data Analytics Bootcamp (2025)**  
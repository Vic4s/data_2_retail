# Proyecto de Analítica Retail - Amazon Sales Report

Proyecto didáctico de análisis de datos para retail/e-commerce usando Python y Jupyter Notebooks.

## 🎯 Objetivo

Aplicar reglas de limpieza claras y exportar un dataset limpio, además de realizar EDA simple y paso a paso sobre archivos de ventas retail. Generar KPIs de retail e insights accionables.

## 📁 Estructura del Proyecto

```
DATA_2/
├── data/
│   ├── raw/              # Datos originales en CSV
│   ├── interm/           # Datos intermedios (parquet)
│   └── clean/            # Datos limpios finales
├── notebooks/            # Notebooks de análisis
│   ├── 02_Limpieza_y_EDA_Amazon.ipynb  # Notebook principal de limpieza y EDA
│   └── ...
├── src/
│   └── soporte.py        # Funciones de utilidad y retail
└── requirements.txt      # Dependencias
```

## 🚀 Requisitos

```bash
pip install pandas numpy matplotlib seaborn pyarrow jupyter
```

O instala desde el archivo requirements.txt:

```bash
pip install -r requirements.txt
```

## 📖 Uso

1. **Abrir el notebook principal:**
   - `notebooks/02_Limpieza_y_EDA_Amazon.ipynb`

2. **Ejecutar el notebook de arriba a abajo:**
   - Cada celda está diseñada para ejecutarse secuencialmente
   - Todas las celdas incluyen prints informativos tras cada paso

3. **El notebook genera:**
   - ✅ Análisis exploratorio paso a paso
   - ✅ KPIs de retail (ventas, conversión, categorías)
   - ✅ Visualizaciones útiles (5 gráficos)
   - ✅ Dataset limpio en `data/clean/Amazon_Sale_Report_clean.parquet`
   - ✅ Insights y recomendaciones accionables

## ✨ Características del Proyecto

### Estilo de Código
- ✅ **Sin clases** - Solo funciones puras y pequeñas
- ✅ **Sin frameworks pesados** - Solo pandas, numpy, matplotlib, seaborn
- ✅ **Funciones puras** - Funciones pequeñas y reutilizables
- ✅ **Celdas cortas** - Cada celda hace una cosa específica
- ✅ **Muchos comentarios** - Código didáctico y explicativo
- ✅ **Prints claros** - Información tras cada paso
- ✅ **Naming consistente** - snake_case para funciones y variables

### KPIs Calculados
- **Ventas Globales:** Total ventas, unidades, ticket promedio
- **Tasa de Conversión:** Completadas vs canceladas
- **Ventas por Categoría:** Análisis de categorías top
- **Ventas por Estado:** Análisis geográfico
- **Análisis Temporal:** Distribución por año, mes, día de semana

### Visualizaciones
1. Evolución temporal de ventas diarias
2. Top 10 categorías por ventas totales
3. Top 10 estados por ventas totales
4. Tasa de conversión por estado
5. Distribución del ticket promedio

## 📚 Funciones Disponibles en `src/soporte.py`

### Análisis Retail:
- `calcular_kpis_ventas()` - Calcula KPIs básicos de ventas
- `calcular_tasa_conversion()` - Calcula tasa de conversión
- `calcular_ventas_por_categoria()` - Ventas agregadas por categoría
- `calcular_ventas_por_estado()` - Ventas agregadas por estado
- `limpiar_montos()` - Limpia columnas de montos
- `crear_columnas_fecha()` - Crea columnas derivadas de fecha
- `exportar_dataset_limpio()` - Exporta dataset limpio a parquet

### Utilidades Generales:
- `cargar_df_list_desde_directorio_csv()` - Carga múltiples CSV
- `normalizar_columnas_df_list()` - Normaliza nombres de columnas
- `resumen_df()` - Resumen completo del dataset
- `nulos_df()` - Análisis de valores nulos
- `convertir_columnas_datetime()` - Conversión de fechas
- `convertir_columna_bool()` - Conversión de booleanos
- `limpiar_columna_texto()` - Limpieza de texto

## 📊 Outputs del Proyecto

1. **Dataset Limpio:** `data/clean/Amazon_Sale_Report_clean.parquet`
   - Datos normalizados y limpios
   - Tipos de datos correctos
   - Columnas derivadas útiles

2. **Análisis Completo:**
   - Resumen de KPIs principales
   - Análisis de conversión
   - Top categorías y estados
   - Recomendaciones accionables

## 🎓 Enfoque Didáctico

Este proyecto está diseñado para ser educativo y reproducible:

- **Celdas cortas:** Cada celda hace una cosa específica
- **Comentarios explicativos:** Cada paso tiene comentarios que explican qué y por qué
- **Prints informativos:** Información clara tras cada paso (shape, % nulos, rangos)
- **Código simple:** Sin arquitectura compleja, fácil de entender
- **Reproducible:** Ejecuta de arriba a abajo sin errores

## 🔍 Insights Generados

El notebook genera recomendaciones accionables sobre:

1. **Inventario:** Qué categorías requieren más stock
2. **Geografía:** Dónde expandir marketing
3. **Conversión:** Cómo reducir cancelaciones
4. **Precios:** Oportunidades para aumentar ticket promedio
5. **Temporal:** Estacionalidad y planificación de campañas

## ⚙️ Configuración

El proyecto detecta automáticamente la raíz del proyecto y configura las rutas relativas. No se requiere configuración adicional.

## 📝 Notas

- Todos los notebooks se ejecutan de arriba a abajo sin errores
- Tras cada bloque hay prints claros (shape, % nulos, % conversiones, rangos)
- Se generan 5 gráficos útiles, no decorativos
- Los insights son accionables y concretos
- No se introducen dependencias ni clases innecesarias
- El código está completamente comentado y es didáctico

## 🤝 Contribuir

Este es un proyecto didáctico. Siéntete libre de usar y modificar según tus necesidades de aprendizaje.

## 📄 Licencia

Proyecto educativo - Uso libre para fines didácticos.

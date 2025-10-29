# 📊 Proyecto de Análisis de Datos: Alura Store Latam

## 🎯 Propósito del Análisis

Este proyecto de Data Science tiene como objetivo principal realizar un **análisis comparativo de rendimiento** de cuatro tiendas para determinar cuál representa la **mejor opción de inversión** o enfoque comercial para un stakeholder clave, el **Sr. Juan**.

El análisis se centra en métricas críticas de negocio como:

- **Ingresos totales** generados por cada tienda
- **Ventas por categoría** cantidad de productos vendidos por categoría en cada tienda 
- **Calificación promedio** de los productos para evaluar la satisfacción del cliente
- **Identificación de los productos más vendidos** para optimizar el inventario y las estrategias de marketing
- **Costo de envío promedio** para medir la eficiencia logística

## 🏗️ Estructura del Proyecto y Organización de Archivos

La estructura del proyecto es simple y está orientada a la ejecución en entornos interactivos como Google Colab.
.
├── AluraStoreLatam.ipynb <-- El notebook principal con el análisis completo
└── README.md <-- Este archivo de documentación

**AluraStoreLatam.ipynb**: Contiene todo el código Python para la importación, limpieza, análisis y visualización de los datos.

**Datos**: Los datos de las cuatro tiendas (`tienda_1.csv` a `tienda_4.csv`) se cargan directamente desde un repositorio de GitHub dentro del notebook, por lo que **no es necesario descargar los archivos CSV por separado**.

## 📈 Ejemplos de Gráficos e Insights Obtenidos

El análisis incluye varias visualizaciones de datos para facilitar la comprensión de las métricas clave.

### 📊 Ingresos Totales por Tienda
Se genera un **gráfico de barras** para visualizar rápidamente el rendimiento económico de cada tienda.

**🔍 Insight Clave**:
> **La Tienda 1 fue la que generó el mayor ingreso total, con $1,150,880,400.00**, lo que la posiciona como la líder en facturación.

### ⭐ Satisfacción del Cliente (Calificación Promedio)
Se analiza la **calificación promedio** de los productos vendidos en cada tienda.

**🔍 Insight Clave**:
> **La Tienda 1 no solo lidera en ingresos, sino que también tiene la mejor calificación promedio (3.19)**, indicando un alto volumen de ventas junto con clientes satisfechos.
> 
> En contraste, **la Tienda 2 registró la calificación promedio más baja (3.03)**.

### 🚚 Costo de Envío y Recomendación Final
Se evaluó el **costo de envío** como factor logístico.

**🔍 Insight Clave**:
> **La Tienda 4 tiene el costo de envío promedio más bajo**, lo cual es una ventaja competitiva en términos logísticos. Sin embargo, **la Tienda 1 tiene el costo de envío más alto**.

## 🏆 Conclusión y Recomendación

**La mejor opción para el Sr. Juan es la Tienda 1**. A pesar de tener un costo de envío más alto, su liderazgo en ingresos y su alta calificación promedio demuestran un modelo de negocio exitoso.

**🎯 Recomendación estratégica**: 
- Buscar estrategias para **reducir el costo de envío** en la Tienda 1
- Enfocarse en potenciar los **productos más vendidos**: 
  - Microondas
  - Iniciando en programación
  - Kit de bancas
  - Cama box

## ⚙️ Instrucciones para Ejecutar el Notebook

Para replicar el análisis completo, sigue estos sencillos pasos:

### 1. Requisitos
Asegúrate de tener instalado Python y las siguientes librerías:

- `pandas` (para manipulación de datos)
- `matplotlib` (para visualización de datos)

Puedes instalar las dependencias con pip:

```bash
pip install pandas matplotlib

2. Ejecución
Abre el entorno de tu preferencia (Jupyter Notebook, JupyterLab o Google Colab)

Carga el archivo AluraStoreLatam.ipynb

Ejecuta todas las celdas de código de forma secuencial

El notebook contiene las URLs para cargar los datos automáticamente, por lo que no se requiere ninguna configuración adicional de archivos de datos

✅ Resultado esperado: Al finalizar la ejecución, podrás ver todos los resultados tabulares, cálculos, gráficos e insights generados.

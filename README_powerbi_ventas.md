# 📊 Dashboard de Ventas por Provincia, Producto y Mes — Power BI

Dashboard en **Power BI** que analiza las ventas 2023 de una empresa de mermeladas y conservas (Frutacor SA): qué provincias concentran las ventas, qué productos se venden más y cómo evolucionaron las unidades mes a mes.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-blue)

<!-- Agregar acá una captura del dashboard: ![Dashboard](capturas/dashboard.png) -->

> Proyecto práctico realizado como parte de mi aprendizaje de Power BI, dentro de la serie **"Data Science desde 0"**.
> <!-- Completar: nombre del curso o plataforma, si el caso proviene de uno -->

---

## 📌 Objetivo

Responder tres preguntas de negocio con un dashboard de una página:

1. ¿En qué provincias se concentra la venta?
2. ¿Qué productos venden más?
3. ¿Cómo evolucionaron las ventas durante el año?

## 📂 Datos

| Archivo | Contenido |
|---|---|
| `Ventas.csv` | 1.656 registros: provincia (`Cod_Prov`), mes, cantidad de unidades y código de producto. Cubre 23 provincias, 6 productos y los 12 meses de 2023, sin valores faltantes |
| `Tablas_Auxiliares.xlsx` | Tres hojas de apoyo: **Datos Geográficos** (código, nombre de la provincia y su capital), **Tabla Capitales** (latitud y longitud de cada capital) y **Productos** (descripción, presentación y volumen) |

**Productos del caso:** mermeladas de frambuesa, naranja y durazno (frasco de 500 cc) y conservas de frambuesa, manzana y peras (lata de 680 y 1500 cc).

## 🔄 Preparación y modelo de datos

Con **Power Query** preparé las tablas antes de modelar:

- Quité las filas de encabezado del archivo de provincias (traía filas de título antes de los datos) y la columna vacía de la tabla de productos.
- Convertí la columna `Mes` (texto como `ene-23`) a tipo fecha.
- Renombré las tablas para trabajar con el modelo: `Ventas`, `Tabla_Provincias`, `Tabla_Capitales` y `Tabla_Productos`.

El modelo conecta la tabla de ventas con las tablas de apoyo por sus claves:

```
Ventas ──(Cod_Prov)──▶ Tabla_Provincias ──(Capital)──▶ Tabla_Capitales
   │
   └────(Producto)──▶ Tabla_Productos
```

## 📈 Visualizaciones

| Visual | Qué muestra |
|---|---|
| **Mapa** | Cantidad de unidades por provincia: el tamaño de cada burbuja representa las unidades vendidas y se ubica en la capital de la provincia (latitud y longitud) |
| **Gráfico de barras** | Cantidad de unidades por producto |
| **Gráfico de líneas** | Cantidad de unidades por mes |

## 🔍 Hallazgos

- Se vendieron **20,2 millones de unidades** en 2023.
- **Crecimiento sostenido:** de unas 251 mil unidades en enero a más de 3,09 millones en diciembre, más de 12 veces. La única pausa fue octubre, con una leve caída frente a septiembre (-0,4%).
- **Fuerte concentración geográfica:** Córdoba (32,1%), Buenos Aires (22,6%) y Mendoza (17,4%) suman el **72,1%** de las unidades. Las otras 20 provincias reparten el 27,9% restante.
- **Mix de productos parejo:** todos los productos están entre el 15,7% y el 17,4% de las unidades. La mermelada de frambuesa es la más vendida y la conserva de frambuesa la menos vendida. Las mermeladas suman el 51,7% y las conservas el 48,3%.

## 🚀 Cómo abrirlo

1. Descargá el repositorio.
2. Abrí `Solución_al_Proyecto_del_Día_2.pbix` con **Power BI Desktop** (gratuito, solo para Windows).
3. Si Power BI pide actualizar las rutas de los datos, apuntá `Ventas.csv` y `Tablas_Auxiliares.xlsx` a la carpeta `data/`.

## 🗂️ Estructura del repositorio

```
├── Solución_al_Proyecto_del_Día_2.pbix   # Dashboard
├── data/
│   ├── Ventas.csv
│   └── Tablas_Auxiliares.xlsx
├── capturas/                             # Imagen del dashboard
└── README.md
```

## 🛠️ Herramientas

Power BI Desktop · Power Query · Modelo de datos con relaciones · Visuales de mapa, barras y líneas

## 🔭 Próximos pasos

- Agregar **tarjetas con indicadores** (total de unidades, provincia líder, crecimiento mensual) y **segmentadores** por provincia, producto y mes.
- Crear **medidas en DAX**: participación porcentual por provincia y producto y variación mes a mes.
- Replicar el análisis en Python (pandas) para validar que los números coincidan.

## 👤 Autor

**Patricio Ruben Cian** · Analista Universitario en Sistemas de Computación · [LinkedIn](https://www.linkedin.com/in/<tu-perfil>) · [GitHub](https://github.com/CianPatricio)

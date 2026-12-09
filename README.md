# Analítica SQL en Oracle y Calidad de Datos

Proyecto de portafolio que demuestra conocimientos de Oracle SQL mediante el modelado de datos relacionales, el análisis de ventas, el uso de funciones analíticas y la validación de la calidad de los datos.

## Descripción del proyecto

Este proyecto simula una pequeña base de datos de ventas que incluye clientes, pedidos y detalles de pedidos. Demuestra cómo utilizar Oracle SQL para estructurar datos relacionales, analizar el rendimiento de ventas e identificar posibles problemas de calidad de datos.

El conjunto de datos contiene registros ficticios creados exclusivamente con fines demostrativos.

## Objetivos

- Diseñar tablas relacionales con claves primarias, claves foráneas y restricciones de validación.
- Insertar datos de prueba en una base de datos Oracle.
- Analizar pedidos y ventas por estado y por cliente.
- Aplicar expresiones de tabla comunes (CTE) y funciones analíticas.
- Identificar posibles problemas de calidad de datos y nombres de clientes duplicados.
- Documentar el modelo de datos y las reglas de integridad.

## Tecnologías

- **Base de datos:** Oracle Database 19c
- **Lenguaje:** Oracle SQL
- **Control de versiones:** Git y GitHub

## Estructura del repositorio

```text
oracle-sql-analytics/
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_insert_sample_data.sql
│   ├── 03_sales_analysis.sql
│   └── 04_data_quality.sql
├── docs/
│   └── data_dictionary.md
└── README.md
```

## Funcionalidades SQL demostradas

| Funcionalidad | Aplicación |
|---|---|
| Modelado relacional | Clientes, pedidos y detalles de pedidos |
| Restricciones | Claves primarias, claves foráneas y restricciones CHECK |
| Agregaciones | `COUNT`, `SUM` y `GROUP BY` |
| Uniones | Integración de información de clientes, pedidos y detalles |
| Manejo de valores nulos | `NVL` |
| Expresiones de tabla comunes | Organización de consultas mediante `WITH` |
| Funciones analíticas | `DENSE_RANK` y `ROW_NUMBER` |
| Calidad de datos | Detección de registros huérfanos, pedidos sin detalles y posibles nombres duplicados |

## Instalación y ejecución

Ejecuta los scripts en el siguiente orden utilizando un cliente SQL conectado a un esquema de Oracle con los permisos necesarios:

1. `sql/01_create_tables.sql` — Crea las tablas y sus restricciones.
2. `sql/02_insert_sample_data.sql` — Inserta los registros de prueba.
3. `sql/03_sales_analysis.sql` — Ejecuta las consultas de análisis de ventas.
4. `sql/04_data_quality.sql` — Ejecuta las validaciones de calidad de datos.

Consulta `docs/data_dictionary.md` para revisar las definiciones de las tablas, las descripciones de las columnas y las relaciones del modelo.

**Nota:** Los scripts están preparados para Oracle SQL. Su ejecución debe validarse en un entorno con Oracle Database.

## Resultados esperados

Con los datos de prueba incluidos, el total de ventas correspondiente a pedidos completados debe ser **5,000.00**.

Las validaciones de calidad están diseñadas para no devolver registros en varias condiciones de error cuando los datos de prueba se cargan correctamente. La consulta de posibles nombres duplicados tampoco debería devolver registros, ya que los clientes de ejemplo tienen nombres diferentes.

## Mejoras futuras

- Incorporar reportes mensuales de ventas y rendimiento de clientes.
- Agregar comparaciones de ventas por período.
- Ampliar las validaciones de calidad con reglas de negocio adicionales.
- Incluir capturas de pantalla o resultados de ejecución de consultas en Oracle Database.
- Integrar Python para el procesamiento y la visualización de datos.

## Autor

**Fernando Robles**

GitHub: [@fernando-robles-data](https://github.com/fernando-robles-data)

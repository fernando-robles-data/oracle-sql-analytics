# Diccionario de datos

## Descripción del proyecto

Este documento describe las tablas utilizadas en el proyecto de analítica SQL en Oracle. El modelo de datos representa un proceso de ventas sencillo que incluye clientes, pedidos y detalles de pedidos.

## 1. Tabla: `CUSTOMERS`

**Objetivo:** Almacena la información de los clientes.

| Columna | Tipo de dato | Restricciones | Descripción |
|---|---|---|---|
| `CUSTOMER_ID` | `NUMBER(10)` | Clave primaria, no nulo | Identificador único del cliente |
| `CUSTOMER_NAME` | `VARCHAR2(100)` | No nulo | Nombre completo del cliente |
| `CITY` | `VARCHAR2(60)` | Admite valores nulos | Ciudad del cliente |
| `CREATED_AT` | `DATE` | No nulo, valor predeterminado `SYSDATE` | Fecha de creación del registro |

## 2. Tabla: `ORDERS`

**Objetivo:** Almacena los pedidos de los clientes y su estado actual.

| Columna | Tipo de dato | Restricciones | Descripción |
|---|---|---|---|
| `ORDER_ID` | `NUMBER(10)` | Clave primaria, no nulo | Identificador único del pedido |
| `CUSTOMER_ID` | `NUMBER(10)` | Clave foránea, no nulo | Cliente que realizó el pedido |
| `ORDER_DATE` | `DATE` | No nulo | Fecha en que se realizó el pedido |
| `STATUS` | `VARCHAR2(20)` | No nulo, restricción CHECK | Estado del pedido: `COMPLETED`, `PENDING` o `CANCELLED` |

## 3. Tabla: `ORDER_ITEMS`

**Objetivo:** Almacena los productos y las cantidades asociadas a cada pedido.

| Columna | Tipo de dato | Restricciones | Descripción |
|---|---|---|---|
| `ITEM_ID` | `NUMBER(10)` | Clave primaria, no nulo | Identificador único del detalle del pedido |
| `ORDER_ID` | `NUMBER(10)` | Clave foránea, no nulo | Pedido al que pertenece el detalle |
| `PRODUCT_NAME` | `VARCHAR2(100)` | No nulo | Nombre del producto |
| `QUANTITY` | `NUMBER(10)` | No nulo, mayor que 0 | Cantidad de productos |
| `UNIT_PRICE` | `NUMBER(12,2)` | No nulo, mayor o igual que 0 | Precio por unidad |

## Relaciones

- Un cliente puede tener varios pedidos.
- Cada pedido pertenece a un único cliente.
- Un pedido puede contener varios detalles.
- Cada detalle pertenece a un único pedido.

## Reglas de integridad de datos

- Las claves primarias identifican de forma única cada registro.
- Las claves foráneas garantizan las relaciones entre clientes, pedidos y detalles de pedidos.
- El estado del pedido debe ser `COMPLETED`, `PENDING` o `CANCELLED`.
- La cantidad de cada detalle debe ser mayor que cero.
- El precio unitario no puede ser negativo.

## Scripts SQL relacionados

1. `sql/01_create_tables.sql` — Crea las tablas y sus restricciones.
2. `sql/02_insert_sample_data.sql` — Inserta datos ficticios de prueba.
3. `sql/03_sales_analysis.sql` — Ejecuta las consultas de análisis de ventas.
4. `sql/04_data_quality.sql` — Realiza validaciones para identificar posibles problemas de calidad de datos.

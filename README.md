# pre-entrega-9
# RetailPro — Análisis de Ventas con SQL Server

Proyecto integrador del curso de **Data Analytics (Coderhouse)**. El objetivo es analizar el desempeño comercial de **RetailPro** utilizando una base de datos relacional (`Ventas_Tech_DB`) en **SQL Server**, consultas analíticas con `JOIN` y agregaciones, y documentación asistida por IA.

## Base de datos y estructura
El análisis se ejecuta sobre la base `Ventas_Tech_DB` en **SQL Server** con las siguientes tablas principales:
- `dbo.ventas`: transacciones de venta (`id_venta`, `fecha_venta`, `id_cliente`, `id_producto`, `cantidad`, `precio_unitario`).
- `dbo.clientes`: datos de clientes y ubicación (`id_cliente`, `nombre`, `ciudad`).
- `dbo.productos`: catálogo de artículos (`id_producto`, `nombre_producto`, `id_categoria`).
- `dbo.categorias`: clasificación de productos (`id_categoria`, `nombre_categoria`).

## Herramientas utilizadas
- **SQL Server** (modelado, consultas analíticas y creación de vistas).
- **Git & GitHub** (control de versiones y documentación del proyecto).
- **IA generativa (versión gratuita)** como co-piloto para revisión de código SQL, validación de consultas y documentación.

## Cómo ejecutar los scripts SQL
1. Abrir **SQL Server Management Studio (SSMS)** o el cliente SQL conectado a tu instancia local.
2. Ejecutar primero el script de creación de la base `Ventas_Tech_DB`, sus tablas y la carga de datos.
3. Ejecutar los scripts de análisis en orden:
   - Consultas de agregación y ranking (Pre-entrega 4) — *nota: verificar que el ranking de productos use `ORDER BY total_generado DESC`.*
   - `m5_consultas_joins.sql` (vista base con `JOIN`, Pre-entrega 5).
4. En caso de crear la vista `dbo.vw_ventas_base`, ejecutar el bloque `CREATE OR ALTER VIEW` sin `ORDER BY` y aplicar los filtros/ordenamiento en la consulta de lectura.

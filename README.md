# 📊 PRIME BI PROJECT

Proyecto de Business Intelligence para centralizar la información de consultores, clientes y actividad.

## Estructura
- **01_estructura/** → creación de esquemas y tablas.
- **02_carga_datos/** → carga de datos desde Excel a PostgreSQL (staging).
- **03_transformaciones/** → limpieza y paso a Data Warehouse (dw).
- **04_utilidades/** → funciones auxiliares y comprobaciones.
- **05_powerbi/** → archivos .pbix y documentación de conexión.

## Conexión a base de datos
- Motor: PostgreSQL (Docker)
- Esquemas: `staging` y `dw`
- Usuario: `postgres`
- Puerto: `5432`

---
> Autor: Pablo del Olmo Somolinos  
> Fecha de inicio: noviembre 2025

# Celestial Bodies Database

Proyecto de bases de datos en PostgreSQL para freeCodeCamp (`universe`).

## Estructura de la base de datos
- `galaxy`: galaxias con tipo, distancia, edad y descripción.
- `star`: estrellas vinculadas a `galaxy` mediante `galaxy_id`.
- `planet`: planetas vinculados a `star` mediante `star_id`.
- `moon`: lunas vinculadas a `planet` mediante `planet_id`.
- `comet`: cometas con período orbital y periodicidad.

## Exportación y restauración
Generar el volcado:
```bash
pg_dump -cC --inserts -U freecodecamp universe > universe.sql

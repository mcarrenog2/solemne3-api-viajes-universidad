# Pruebas de la API hechas por Martín Riquieros Suazo

Probé la API publicada desde la consola del navegador (Chrome). Cada prueba usa un viaje creado por mí, así que no se tocaron los datos de ejemplo.

| Prueba | Código esperado | Código obtenido |
|---|---|---|
| POST con datos válidos | 201 | 201 |
| PUT del viaje creado | 200 | 200 |
| PATCH del atraso | 200 | 200 |
| DELETE del viaje creado | 200 | 200 |
| GET del viaje ya eliminado | 404 | 404 |
| POST con atraso_min = 999 | 400 | 400 |
| DELETE sin id | 405 | 405 |

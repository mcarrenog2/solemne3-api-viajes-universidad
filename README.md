# API REST · Viajes a la universidad

API pública escrita en **Python**, publicada en **Cloudflare Workers** y con datos guardados en **Cloudflare D1** (SQL). Proyecto de la Solemne 3 de *Taller de Programación II* (Universidad San Sebastián).

> Los datos de este repositorio son **ficticios**. Representan la situación, pero no son registros reales de nadie.

## 🔗 Cómo acceder a la API

**URL base:** [https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev](https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev)
**Publicada en:** Cloudflare Workers (base de datos Cloudflare D1)

No hace falta instalar nada ni iniciar sesión. Pega cualquiera de estas direcciones en la barra de tu navegador:

| Qué verás | URL |
|---|---|
| Presentación de la API y sus rutas | [/](https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev/) |
| Listado de viajes | [/viajes](https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev/viajes) |
| Un viaje | [/viajes/1](https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev/viajes/1) |
| Filtro por medio de transporte | [/viajes?medio=Micro](https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev/viajes?medio=Micro) |
| Filtro por estado | [/viajes?estado=Atraso%20grave](https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev/viajes?estado=Atraso%20grave) |
| Resumen de puntualidad | [/viajes/resumen](https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev/viajes/resumen) |

Desde el navegador solo se pueden hacer consultas `GET`. Los métodos `POST`, `PUT`, `PATCH` y `DELETE` se prueban con los [ejemplos de uso](#ejemplos-de-uso).

## 👥 Integrantes

| Nombre completo | Sección |
|---|---|
| Martín Carreño Gallardo | 2 |
| Martín Riquieros Suazo | 2 |

## 🧭 El problema

**1. ¿Cuál es el problema?**
Los dos estudiamos en el campus Bellavista de la Universidad San Sebastián, en Valparaíso, y varias veces por semana nos trasladamos hasta allá en transporte público (micro, colectivo o metro, según el día). El tiempo del viaje cambia mucho de un día a otro: saliendo a la misma hora, a veces demoramos cerca de 35 minutos y otras veces más de una hora, por tacos, micros que no pasan a su hora o combinaciones que se pierden. Como no anotamos nada, cada mañana decidimos «a ojo» a qué hora salir y en qué irnos. El resultado es que una o dos veces por semana llegamos tarde a clases, perdemos el inicio de la clase y, a veces, la asistencia.

**2. ¿A quién afecta?**
A nosotros, los dos integrantes de la dupla, y a nuestros compañeros de curso que hacen trayectos parecidos.

**3. ¿Qué datos hay que guardar o consultar?**
De cada viaje: la ruta, el medio de transporte, la fecha, la hora de salida, cuánto duró y cuántos minutos de atraso tuvo respecto del inicio de la clase. Con esos datos se puede saber qué medio es el más puntual, cuánto se demora en promedio cada uno y cuántas veces se llega a tiempo.

**4. ¿Por qué una API?**
Para que distintos programas usen los mismos datos: una planilla de Excel o Google Sheets que grafique los atrasos, una página web donde anotar el viaje al llegar a la universidad o una app de celular que avise a qué hora conviene salir.

## 📦 Recurso y campos

Recurso: `viajes`.

| Campo | Tipo | Reglas de validación |
|---|---|---|
| `id` | entero | Lo asigna la base de datos. No se envía. |
| `ruta` | texto | Obligatorio. De 1 a 60 caracteres. |
| `medio` | categoría | Obligatorio. Uno de: `Micro`, `Metro`, `Colectivo`, `Auto`, `Bicicleta`, `A pie`. |
| `fecha` | fecha | Obligatorio. Formato `AAAA-MM-DD` y fecha real del calendario. |
| `hora_salida` | hora | Obligatorio. Formato `HH:MM` de 24 horas. |
| `duracion_min` | entero | Obligatorio. Entre 1 y 600 minutos. |
| `atraso_min` | entero | Obligatorio. Entre 0 y 240 minutos (0 = llegué a tiempo). |
| `estado` | texto | **Calculado por la API** (no se guarda ni se envía): `A tiempo`, `Atraso leve` (1 a 10 min) o `Atraso grave` (más de 10 min). |

### Lógica propia del problema

- **Campo calculado `estado`:** clasifica cada viaje según su atraso.
- **Filtros** en el listado: `?medio=`, `?fecha=` y `?estado=` (se pueden combinar).
- **Resumen** en `/viajes/resumen`: total de viajes, porcentaje a tiempo, atraso y duración promedio, el **medio de transporte más puntual** y las cifras de cada medio.

## 🛣️ Endpoints

| Método | Ruta | Qué hace | Respuesta correcta |
|---|---|---|---|
| GET | `/` | Presenta la API y lista sus rutas | 200 |
| GET | `/viajes` | Lista los viajes (filtros opcionales) | 200 |
| GET | `/viajes/resumen` | Entrega estadísticas de puntualidad | 200 |
| GET | `/viajes/{id}` | Obtiene un viaje | 200 |
| POST | `/viajes` | Crea un viaje (JSON con los 6 campos) | 201 |
| PUT | `/viajes/{id}` | Reemplaza un viaje completo | 200 |
| PATCH | `/viajes/{id}` | Modifica solo los campos enviados | 200 |
| DELETE | `/viajes/{id}` | Elimina un viaje | 200 |

Códigos de error: `400` datos inválidos · `404` no existe · `405` método no permitido · `409` se alcanzó el máximo de viajes · `413` cuerpo demasiado grande · `429` demasiadas peticiones · `500` error interno.

## 🧪 Ejemplos de uso

Cada ejemplo crea su propio viaje y trabaja sobre él, así que se pueden copiar y ejecutar tal como están sin tocar los datos de ejemplo. El `id` que asigna la API puede ser distinto al que se muestra aquí.

### PowerShell (Windows)

```powershell
$api = "https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev"

# GET: listar y obtener uno
Invoke-RestMethod "$api/viajes"
Invoke-RestMethod "$api/viajes/1"

# POST: crear un viaje (responde 201 con el id asignado)
$nuevo = @{ ruta = "Casa a campus Bellavista"; medio = "Micro"; fecha = "2026-11-30"; hora_salida = "07:20"; duracion_min = 45; atraso_min = 8 } | ConvertTo-Json
$creado = Invoke-RestMethod "$api/viajes" -Method Post -Body $nuevo -ContentType "application/json"
$creado
$id = $creado.id

# PUT: reemplazar por completo el viaje recién creado
$todo = @{ ruta = "Casa a campus Bellavista"; medio = "Colectivo"; fecha = "2026-11-30"; hora_salida = "07:30"; duracion_min = 32; atraso_min = 0 } | ConvertTo-Json
Invoke-RestMethod "$api/viajes/$id" -Method Put -Body $todo -ContentType "application/json"

# PATCH: cambiar solo el atraso
Invoke-RestMethod "$api/viajes/$id" -Method Patch -Body '{"atraso_min": 5}' -ContentType "application/json"

# DELETE: eliminar el viaje recién creado
Invoke-RestMethod "$api/viajes/$id" -Method Delete

# Errores: un dato inválido (400) y un viaje que no existe (404)
$malo = @{ ruta = "Casa a campus Bellavista"; medio = "Micro"; fecha = "2026-11-30"; hora_salida = "07:20"; duracion_min = 45; atraso_min = 999 } | ConvertTo-Json
try { Invoke-RestMethod "$api/viajes" -Method Post -Body $malo -ContentType "application/json" } catch { $_.Exception.Response.StatusCode.value__; $_.ErrorDetails.Message }
try { Invoke-RestMethod "$api/viajes/9999" } catch { $_.Exception.Response.StatusCode.value__; $_.ErrorDetails.Message }
```

### curl (macOS, Linux o Git Bash)

```bash
API=https://solemne3-api-viajes-uni.mcarrenog-uss.workers.dev

# GET: listar y obtener uno
curl "$API/viajes"
curl "$API/viajes/1"

# POST: crear un viaje y guardar su id
ID=$(curl -s -X POST "$API/viajes" -H "Content-Type: application/json" -d '{"ruta":"Casa a campus Bellavista","medio":"Micro","fecha":"2026-11-30","hora_salida":"07:20","duracion_min":45,"atraso_min":8}' | grep -o '"id": *[0-9]*' | grep -o '[0-9]*')
echo "Viaje creado con id $ID"

# PUT, PATCH y DELETE sobre el viaje recién creado
curl -X PUT    "$API/viajes/$ID" -H "Content-Type: application/json" -d '{"ruta":"Casa a campus Bellavista","medio":"Colectivo","fecha":"2026-11-30","hora_salida":"07:30","duracion_min":32,"atraso_min":0}'
curl -X PATCH  "$API/viajes/$ID" -H "Content-Type: application/json" -d '{"atraso_min":5}'
curl -X DELETE "$API/viajes/$ID"

# Errores: -i muestra el código de estado (404)
curl -i "$API/viajes/9999"
```

### Respuestas obtenidas

Estas son las respuestas reales de la API publicada.

`POST /viajes` → **201 Created**

```json
{
  "id": 6,
  "ruta": "Casa a campus Bellavista",
  "medio": "Micro",
  "fecha": "2026-11-30",
  "hora_salida": "07:20",
  "duracion_min": 45,
  "atraso_min": 8,
  "estado": "Atraso leve"
}
```

`PUT /viajes/6` → **200 OK** (reemplaza el viaje completo)

```json
{
  "id": 6,
  "ruta": "Casa a campus Bellavista",
  "medio": "Colectivo",
  "fecha": "2026-11-30",
  "hora_salida": "07:30",
  "duracion_min": 32,
  "atraso_min": 0,
  "estado": "A tiempo"
}
```

`PATCH /viajes/6` con `{"atraso_min": 5}` → **200 OK** (cambia solo ese campo)

```json
{
  "id": 6,
  "ruta": "Casa a campus Bellavista",
  "medio": "Colectivo",
  "fecha": "2026-11-30",
  "hora_salida": "07:30",
  "duracion_min": 32,
  "atraso_min": 5,
  "estado": "Atraso leve"
}
```

`DELETE /viajes/6` → **200 OK**

```json
{
  "mensaje": "Viaje 6 eliminado.",
  "eliminado": {
    "id": 6,
    "ruta": "Casa a campus Bellavista",
    "medio": "Colectivo",
    "fecha": "2026-11-30",
    "hora_salida": "07:30",
    "duracion_min": 32,
    "atraso_min": 5
  }
}
```

`POST /viajes` con un dato inválido (`atraso_min` = 999) → **400 Bad Request**

```json
{ "error": "'atraso_min' debe ser un número entero entre 0 y 240." }
```

`GET /viajes/9999` → **404 Not Found**

```json
{ "error": "No existe el viaje 9999." }
```

`DELETE /viajes` (método no permitido en esa ruta) → **405 Method Not Allowed**

```json
{ "error": "Método no permitido." }
```

## 🔒 Seguridad

La API es pública, así que cualquiera puede llamarla. Estas son las protecciones:

- **Límite de peticiones:** 25 cada 10 segundos por IP. Si se supera, responde `429` con la cabecera `Retry-After: 10`. Se configura en `wrangler.toml`. Evita que alguien sature la API o agote la cuota gratuita de la cuenta.
- **Topes de datos:** máximo 100 viajes (`409` al intentar crear el 101), textos de hasta 60 caracteres, rangos numéricos, cuerpo JSON de hasta 2 KB (`413` si es mayor) y lecturas de hasta 100 filas. Así la base no puede crecer sin control.
- **Validación:** se rechazan campos desconocidos, tipos incorrectos, fechas y horas inexistentes, valores fuera de rango y `NaN`/`Infinity`, siempre con `400` y un mensaje claro.
- **SQL con parámetros:** todas las consultas usan `?` y `.bind()`. Nunca se pega texto del usuario dentro del SQL, lo que evita la inyección SQL.
- **Errores sin detalles internos:** un `500` solo dice «Error interno del servidor»; el detalle técnico queda en el registro del Worker.
- **Sin secretos en el código:** no hay contraseñas, tokens ni claves en el repositorio. El `database_id` solo identifica la base y no permite acceder a ella.
- **CORS abierto:** cualquier página web puede consumir la API.

## 🚀 Cómo ejecutarla

El código de este repositorio es el que está publicado en Cloudflare Workers, con la base de datos en Cloudflare D1.

Para publicarla en otra cuenta:

1. Crear una base D1 llamada `solemne3-db` y pegar su ID en `wrangler.toml`.
2. En Cloudflare, conectar el repositorio desde *Cómputo → Workers y Pages → Crear aplicación → Connect GitHub*. El nombre del proyecto debe ser igual a `name` en `wrangler.toml`; el comando de despliegue es `npx wrangler deploy`.
3. Activar la URL `workers.dev` del Worker en *Settings → Domains & Routes*.
4. Pegar `docs/datos_ejemplo.sql` en la consola de D1 para cargar datos ficticios (una sola vez).

### Estructura del repositorio

```
src/entry.py            código de la API (Python)
wrangler.toml           configuración: nombre del Worker, base D1 y límite de peticiones
docs/datos_ejemplo.sql  datos ficticios para cargar en la base
docs/pruebas.md         registro de las pruebas hechas a la API publicada
README.md               esta documentación
```

## ✅ Pruebas realizadas

Martín Riquieros probó la API publicada desde la consola de Chrome con un viaje creado para la prueba, sin modificar los datos de ejemplo. Se probaron los cinco métodos y los casos de error (400, 404 y 405), y los siete códigos obtenidos coinciden con los esperados. El detalle está en [docs/pruebas.md](docs/pruebas.md).

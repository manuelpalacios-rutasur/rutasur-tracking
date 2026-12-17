# RutaSur Tracking

API de rastreo de envíos de **RutaSur Courier**, operador logístico de última milla con operación en Lima, Arequipa y Trujillo. Empresa, personas y datos son **ficticios**: es el caso común del curso *DevOps & Project Management Fundamentals* (DMC).

## Qué hace hoy

| Método y ruta | Qué devuelve |
|---|---|
| `GET /health` | `{"estado": "ok"}` si la API está arriba |
| `GET /envios/{codigo}` | El envío con su estado actual, su distrito de destino y su historial |

Los envíos de ejemplo están en `datos/envios.json`. Los códigos tienen el formato `LIM-48213`, `AQP-10577` o `TRU-20931` (prefijo de ciudad, guion y 5 dígitos). Estados: Registrado → En almacén → En ruta → Entregado, o Incidencia.

El backlog está en Jira, en el espacio **RutaSur Tracking** (clave `RST`). Lo que falta (registro de eventos, validaciones, mensajes en español) son historias del Sprint 1.

## Cómo trabajamos (GitHub Flow)

1. Cada cambio sale de `main` en una rama con la clave de Jira en MAYÚSCULAS: `RST-4-registrar-evento`.
2. Cada commit empieza con la clave: `RST-4 Agrega POST /envios/{codigo}/eventos`.
3. El cambio entra a `main` solo por un pull request con la clave en el título (`RST-4 Registrar un cambio de estado del envío`), revisado y aprobado por otra persona del equipo.
4. Después del merge, se borra la rama.

## Cómo correrlo en tu equipo (opcional)

Requiere **Python 3.11 o superior** (FastAPI 0.165 no funciona con versiones anteriores).

```bash
python -m venv .venv
source .venv/bin/activate        # en Windows (Git Bash): source .venv/Scripts/activate
pip install -r requirements.txt
pytest                           # corre los tests de la carpeta tests/
fastapi dev main.py              # levanta la API en http://127.0.0.1:8000 (documentación en /docs)
```

## Estructura
## fuente ManuelPalaciosssss
```text
main.py              la API (FastAPI)
datos/envios.json    envíos de ejemplo
tests/               tests con pytest y TestClient
requirements.txt     dependencias con versión fija
pyproject.toml       Python requerido y configuración de pytest
```

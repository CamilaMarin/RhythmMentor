# RhythmMentor

RhythmMentor ayuda a personas que practican batería de forma autodidacta a organizar sesiones, practicar patrones y seguir su progreso. La app combina un mentor con IA, ejercicios respaldados por fuentes y un secuenciador rítmico interactivo.

## Demo

Haz clic en la imagen para reproducir el clip de 33 segundos con audio, a velocidad normal. [Ver la grabación completa](grabacion.mov).

[![Ver demo de RhythmMentor](docs/gates/gate3/evidencias/miniatura-demo.png)](docs/gates/gate3/evidencias/demo-rhythmmentor.mov)

En el frontend puedes:

- Generar una propuesta de práctica con nivel, objetivo, duración y tempo.
- Revisar ejercicios y fuentes, y ver una abstención cuando falta respaldo.
- Practicar patrones, escuchar el ritmo y ajustar el tempo.
- Guardar sesiones, registrar feedback y consultar historial y progreso.

## Ejecutar localmente

Requisitos: Docker y una API key de Google Gemini. Crea `.env` a partir de `.env.example` y define `GEMINI_API_KEY`. Luego, desde la raíz:

```bash
docker compose run --build --rm api python -m src.rhythmmentor.rag.indexar_corpus --aplicar
docker compose up --build -d
```

Abre [http://localhost:8080](http://localhost:8080). La documentación de API está en [http://localhost:8080/api/docs](http://localhost:8080/api/docs). Las solicitudes reales a Gemini pueden estar sujetas a límites o costos de la cuenta.

## Arquitectura

```mermaid
flowchart LR
    A[Frontend React] --> B[API FastAPI]
    B --> C[Gemini]
    B --> D[Chroma RAG]
    B --> E[SQLite]
    D --> F[Fuentes y abstención]
    C --> G[Propuesta de práctica]
    F --> H[Revisión y práctica]
    G --> H
    H --> I[Feedback e historial]
```

La integración actual usa Gemini, Chroma y SQLite. El frontend está en `frontend/`; la API y los módulos de producto están en `api/` y `src/rhythmmentor/`.

## Desarrollo

Para instalar dependencias Python y ejecutar las pruebas simuladas:

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -v
```

Las pruebas no necesitan una API key y no envían solicitudes reales a Gemini. Para desarrollar el frontend, consulta [frontend/README.md](frontend/README.md); para las pruebas y llamadas de API, consulta [api/README.md](api/README.md).

## Documentación

- [Guía de uso y operación](docs/operations/README.md)
- [Arquitectura](docs/architecture/README.md)
- [Evaluaciones](docs/evaluations/README.md)
- [Prompts](docs/prompts/README.md)
- [Gobernanza](docs/governance/README.md)
- [Material y cierre del curso](docs/gates/README.md)
- [Pendientes del proyecto](docs/TODO.md)

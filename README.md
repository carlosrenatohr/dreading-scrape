# dreading-scrape

Scraper for the Catholic **daily liturgical readings** from [Ciudad Redonda](https://www.ciudadredonda.org). It parses today's readings and the upcoming dated event pages, then sends them to the DReading Worker in production. The Worker enriches each reading, stores it in D1, and stores its illustration in R2.

> **Production uses the Worker path.** Redis and MongoDB remain as a legacy/local option when `INGEST_URL` is empty. The scheduled GitHub Actions workflow runs daily; manual runs can re-ingest readings and ask the Worker to retry enrichment.

## Flujo de producción

```mermaid
flowchart LR
  Source["Ciudad Redonda<br/>hoy + próximos días"]
  Actions["GitHub Actions<br/>diario o manual"]
  Scraper["Scraper<br/>descarga y parsea"]
  Worker["Cloudflare Worker<br/>POST /api/ingest"]
  AI["Workers AI<br/>reflexión + Flux"]
  D1[("D1<br/>lecturas")]
  R2[("R2<br/>ilustración del día")]
  Clients["API de lecturas<br/>PWA · Landing · Bot"]

  Source --> Scraper
  Actions --> Scraper
  Scraper -->|"JSON + Bearer token"| Worker
  Worker --> AI
  AI -->|"texto + imagen"| Worker
  Worker --> D1
  Worker --> R2
  D1 --> Clients
  R2 --> Clients
```

El scraper no llama a la IA directamente: manda la lectura al endpoint protegido del Worker. Al reingresar una fecha, el Worker intenta de nuevo el enriquecimiento.

## Componentes

- `lectura.py` — entry point. Parsea la página de hoy y camina las páginas fechadas siguientes.
- `services/bs_helper.py` — parser BeautifulSoup para los formatos de lectura.
- `services/source.py` — encuentra enlaces de fechas y extrae la fecha de cada URL.
- `services/ingest.py` — `IngestClient` hace `POST /api/ingest` cuando `INGEST_URL` está configurada.
- `services/db.py` y `services/db_cache.py` — ruta legacy/local a MongoDB y Redis; no son el almacén de producción del Worker.

Payload de lectura antes del enriquecimiento del Worker:

```json
{
  "title": "Evangelio y Lecturas del Lunes de la XV Semana del Tiempo Ordinario",
  "date_title": "13 de julio de 2026",
  "date_raw": "2026-07-13T00:00:00Z",
  "lecturas": [
    { "title": "Primera Lectura", "content": "...", "first_line": "...", "last_line": "Palabra de Dios" },
    { "title": "Salmo", "content": "...", "first_line": "...", "psalm": "..." },
    { "title": "Evangelio", "content": "...", "first_line": "...", "last_line": "Palabra del Señor" }
  ]
}
```

## Stack

- Python 3.11
- `requests` (HTTP), `beautifulsoup4` (parsing), `python-dotenv` (config)
- MongoDB + Redis are only needed for the legacy/local path
- Production storage and enrichment: Cloudflare Worker, D1, R2, and Workers AI

## Quickstart local (ruta legacy)

```bash
cp .env.demo .env                 # local defaults point at the bundled mongo + redis
docker compose up -d mongo redis  # start the datastores
docker compose run --rm scraper   # fetch → parse → cache → persist, then exit
```

Inspect what was stored:

```bash
docker compose exec mongo mongosh --quiet \
  --eval 'db.getSiblingDB("dailyreading").readings.find().limit(1).pretty()'
```

Tear down (drops the local data volume):

```bash
docker compose down -v
```

> **Nota:** Docker usa la ruta legacy de MongoDB/Redis. Para probar el Worker se necesitan `INGEST_URL` y `INGEST_TOKEN`; no pongas el token en Git ni en este README.

## Running without Docker

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.demo .env      # then edit for your own Mongo/Redis
python lectura.py      # run from the repo root so `services` imports resolve
```

## Configuration

Para la ruta legacy/local, copia `.env.demo` a `.env`. En producción, GitHub Actions recibe la configuración del Worker desde GitHub Actions secrets.

| Variable / secret | Uso | Dónde configurarla |
| --- | --- | --- |
| `INGEST_URL` | URL completa `https://dreading-api-worker.nativerse.workers.dev/api/ingest` | GitHub repo secret `INGEST_URL` |
| `INGEST_TOKEN` | Bearer token compartido con el Worker | GitHub repo secret; mismo valor que el secret del Worker |
| `DB_URI`, `DB_NAME` | MongoDB de la ruta legacy | `.env` local |
| `UPSTACK_ENDPOINT`, `UPSTACK_PORT`, `UPSTACK_PASSWORD`, `UPSTACK_SSL` | Redis de la ruta legacy | `.env` local |

## Scheduled runs (production)

`.github/workflows/scraper.yaml` runs the scraper daily via GitHub Actions and supports `workflow_dispatch`. The workflow requires the `INGEST_URL` and `INGEST_TOKEN` repository secrets.

## Ejecución manual

| Objetivo | Cómo hacerlo | Resultado |
| --- | --- | --- |
| Reintentar lecturas actuales | GitHub → **Actions** → **Daily Reading Scraping** → **Run workflow** | Ejecuta la misma ruta programada; el Worker recibe las lecturas extraídas hoy. |
| Reintentar una fecha específica | Ejecutar `INGEST_URL=... INGEST_TOKEN=... python -m lectura` en un entorno confiable | Para una lectura dirigida, primero configura la fecha/fuente que quieras procesar; este comando normal no ofrece selector de fecha. |
| Recuperar fechas anteriores | Ejecutar `backfill.py` en un entorno confiable | Camina hacia atrás desde la página de eventos y reingresa lecturas hasta la fecha indicada. |

Ejemplo de backfill para un tramo de hasta 14 páginas, terminando en la fecha indicada:

```bash
export INGEST_URL="https://dreading-api-worker.nativerse.workers.dev/api/ingest"
read -rsp "INGEST_TOKEN: " INGEST_TOKEN; export INGEST_TOKEN; echo
python backfill.py --until 2026-09-03 --days 14
unset INGEST_TOKEN
```

`--until` es la fecha inclusiva más antigua; el script camina hacia atrás desde mañana. Antes de un backfill, valida en el código que cada lectura histórica se envíe al Worker y que el token esté disponible para el scraper. No pegues el token en terminales compartidas, logs, issues ni commits. Haz tramos pequeños: cada lectura reingresada puede volver a invocar Workers AI.

## Presupuesto de imágenes

El Worker intenta generar la ilustración durante la ingesta y guarda una imagen por fecha en R2. La PWA y la landing reciben una URL y reutilizan esa imagen; no se llama a Flux cada vez que una persona abre la página. Esto evita inferencias repetidas y el envío de base64 dentro del HTML.

Workers AI y R2 tienen asignaciones gratuitas con límites; revisa el uso de tu cuenta antes de un backfill grande. Consulta la [tarifa de Workers AI](https://developers.cloudflare.com/workers-ai/platform/pricing/) y la [tarifa de R2](https://developers.cloudflare.com/r2/pricing/). La imagen se genera durante la ingesta (no en cada visita). La URL pública de imagen usa el propio Worker; R2 es el almacenamiento de origen.

## License

Apache 2.0 — see [LICENSE](./LICENSE).

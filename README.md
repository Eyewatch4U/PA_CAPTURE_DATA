# PA_CAPTURE_DATA

Captura automática del snapshot de Meltwater para el **Monitor Adelante
Panameñista** (illuminati Lab · NSGroup). Misma estructura que **asoban / Itaú**:
corre **directo en GitHub Actions** (cron propio), sin cron-job.org ni Make, y
postea el JSON crudo directo al Worker de Cloudflare.

```
GitHub Actions (cron propio, cada 30 min)
  → capture_meltwater.py  (Playwright: baja el .gz, valida señal, descomprime)
  → POST JSON crudo  https://monitoradelante.<sub>.workers.dev/ingest   (x-sync-token)
  → Worker (monitoradelante) lo parsea con extractMeltwater() → KV (mw:latest)
  → Dashboard /adelante-panama
```

El Worker (`worker_adelante_panama.js`) y su `wrangler.toml` se despliegan aparte
en Cloudflare (no viven en este repo público, para no exponer el dataset ni las
contraseñas por defecto).

## Contenido
- `capture_meltwater.py` — abre el reporte público, espera el
  `insightPageSnapshot.json.gz`, valida señal (>0), lo descomprime y lo postea
  crudo al Worker con User-Agent de navegador (Cloudflare banea el UA de urllib).
- `.github/workflows/meltwater.yml` — único workflow, `on: schedule` cada 30 min
  (+ `workflow_dispatch` para correr a mano). Runner `ubuntu-latest`.
- `requirements.txt` — `playwright`.

## Secrets del repo (Settings → Secrets and variables → Actions)
| Secret | Qué es |
|---|---|
| `MELTWATER_URL` | URL **pública** del snapshot (`app.meltwater.com/report/public/<ID>/snapshot` o la forma `.../insight-pages/snapshot?snapshot_token=...`). |
| `MELTWATER_PASSWORD` | Passcode del reporte (vacío si no hay gate). |
| `WORKER_INGEST_URL` | `https://monitoradelante.<sub>.workers.dev/ingest` |
| `SYNC_TOKEN` | Mismo valor que el secret `SYNC_TOKEN` del Worker. |

## Puesta en marcha
1. Crear el repo público y subir estos archivos.
2. Cargar los 4 secrets de arriba.
3. Actions → **Meltwater Capture · Adelante Panameñista** → **Run workflow**
   (primera corrida manual). Después corre solo cada 30 min.

## Verificación
`GET https://monitoradelante.<sub>.workers.dev/health` → `kv_bound:true`; tras una
corrida OK, el dashboard `/adelante-panama` muestra datos frescos. Si la corrida
falla, bajar el artifact `debug-<run_id>` del run.

> Nota: el cron de Actions puede demorarse algunos minutos bajo carga de GitHub;
> es normal. El `workflow_dispatch` permite forzar una corrida cuando quieras.

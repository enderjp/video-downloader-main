# video-downloader-main

Servicio FastAPI listo para deploy directo (sin Docker) que expone un scraper de Facebook basado en Selenium para extraer texto, imágenes y videos de posts públicos.

## Requisitos

- Python 3.11+
- Google Chrome o Chromium instalados en el servidor
- Variables opcionales:
  - `SCRAPER_MAX_CONCURRENT` (por defecto `1`)
  - `SCRAPER_BLOCK_IMAGES` (`true/false`, controla si se bloquean imágenes por defecto)

## Instalación local

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Ejecuta el servidor:

```powershell
uvicorn main_selenium:app --host 127.0.0.1 --port 8001 --reload
```

Abre `http://127.0.0.1:8001/docs` para probar los endpoints.

## Endpoints principales

- `POST /scrape` – Scrapea texto e imágenes de un post
- `GET /scrape?url=...`
- `POST /scrape/images-only` – Solo URLs de imágenes (no bloquea imágenes)
- `POST /scrape/page` – N posts de una página
- `GET|POST /scrape/video` – Obtiene la URL directa del video
- `GET /status` – Estado del scraper (concurrency)
- `GET /health` – Health check

## Render (servicio web sin Docker)

1. Crea un nuevo **Web Service** apuntando a este repo.
2. Configura:
   - **Build Command**:
     ```bash
     apt-get update && apt-get install -y chromium && pip install -r requirements.txt
     ```
   - **Start Command**:
     ```bash
     uvicorn main_selenium:app --host 0.0.0.0 --port $PORT
     ```
3. Variables de entorno recomendadas:
   - `CHROME_BIN=/usr/bin/chromium`
   - `SCRAPER_MAX_CONCURRENT=1`
   - `SCRAPER_BLOCK_IMAGES=true`
4. Habilita logs y reinicios automáticos en Render para observar el scraper.

## Checklist antes de subir a GitHub

1. Inicializa el repo:
   ```powershell
   git init
   git add .
   git commit -m "feat: init video-downloader-main"
   ```
2. Crea un repositorio vacío en GitHub y copia el `remote`.
3. Conecta y sube:
   ```powershell
   git remote add origin https://github.com/<user>/video-downloader-main.git
   git push -u origin main
   ```

## Licencia

MIT.

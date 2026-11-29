# AGENTS.md

Local LLM "web agent": a Python agent loop that talks to a self-hosted
`llama.cpp` server and uses a SearXNG instance for web search plus a URL
fetcher. Everything is a personal, single-machine setup. No CI, no tests, no
lint, no dependency manifests.

## Runtime prerequisites

El script `./llm` gestiona todos los servicios. Dependen de un proyecto
hermano *fuera de este repo*:
`~/Proyectos/llama/src/llama.cpp/build/bin/llama-server` y un modelo GGUF en
`~/Proyectos/llama/models/*.gguf`. Si esas rutas no existen, `./llm` saldrá
con un error.

- **llama.cpp server → `127.0.0.1:8080`** gestionado por `./llm`.
  En modo `web` escucha en `0.0.0.0` para que el contenedor de Open WebUI lo
  alcance vía `host.docker.internal`.
- **SearXNG → `127.0.0.1:8081`** gestionado por `./llm` (Docker Compose en
  `searxng/`). Lo consumen el agente (`agent/`) y la búsqueda web nativa de
  Open WebUI.
- **API del agente → `0.0.0.0:8090`** gestionada por `./llm api` con
  autenticación opcional vía `API_KEY`. Ya no se usa en modo `web`; sirve a
  otras apps de la red local y a OpenCode si se configura contra la API.
- **Open WebUI → `http://localhost:3000`** gestionado por `./llm web` (Docker
  Compose en `open-webui/`). Se conecta directamente a llama-server (`:8080`)
  y a SearXNG para la búsqueda nativa. Para contextos largos usar `./llm web-long`
  (modelo ligero con `CTX=40960`).
- **OpenCode** (opcional) lee `opencode.json` del repo y se conecta a
  llama-server directamente. También existe un plan B con MCP documentado
  más abajo.

## Commands

### Modos de uso con `./llm`

```bash
./llm cli          # Terminal interactiva (llama-server + SearXNG + agente)
./llm cli-long     # Terminal interactiva para contextos largos (modelo ligero, CTX=40960)
./llm api          # API en 0.0.0.0:8090 (requiere API_KEY si está definida)
./llm web          # Navegador con Open WebUI (todo el stack)
./llm web-long     # Navegador con Open WebUI para contextos largos (modelo ligero, CTX=40960)
./llm status       # Ver qué servicios están corriendo
./llm stop         # Detener todo
./llm webui-reset  # Restablecer la contraseña de admin de Open WebUI
```

### Comandos individuales (legacy / depuración)

```bash
# Iniciar SearXNG manualmente (primera vez / después de reiniciar).
cd searxng && docker compose up -d
curl -s 'http://127.0.0.1:8081/search?q=Python&format=json' | python3 -m json.tool

# Ejecutar el agente (llama-server y SearXNG deben estar en marcha).
python3 agent/agent.py "tu pregunta"
python3 agent/agent.py --debug "tu pregunta"   # traza detallada en stderr

# Usar OpenCode (la API debe estar en marcha vía ./llm api).
opencode run "¿Cuál es la última versión estable de Python?"
opencode tui
```

### Parada

```bash
./llm stop
```

No hay suite de tests ni verificación automática. La única comprobación real
es ejecutar `agent/agent.py` o `./llm cli` contra los servicios activos.

## Architecture gotchas

- **Pure Python stdlib only for the agent tools.** No `requirements.txt`, no
  venv, no packages to install for `agent/*.py` (uses `urllib`, `subprocess`,
  `json`, `re`, `gzip`, `concurrent.futures`). The API (`server/main.py`) is
  the exception: it runs inside `.venv/` with `fastapi` + `uvicorn`. Do not
  add third-party dependencies to the agent without confirming — the
  zero-install design is intentional. `fetch_url.py` deliberately refuses
  Brotli (`br`) rather than pull in a dep.
- **The three Python files are importable modules AND standalone CLIs.**
  `agent.py` imports `search()` from `web_search.py` and `fetch()` from
  `fetch_url.py` and calls them in-process (no subprocesses). Both tools are
  still runnable standalone (`python3 agent/web_search.py "query"`,
  `python3 agent/fetch_url.py URL`) and print JSON to stdout. The API
  (`server/main.py`) imports the same functions — keep them import-safe
  (no side effects at import time).
- **The model name is auto-detected at runtime.** `agent.py` queries
  `llama-server`'s `/v1/models` and uses the loaded GGUF's id, falling back to
  `DEFAULT_MODEL = "local-model"` when the server is unreachable (llama-server
  ignores the request's model field anyway). Los modelos por modo se configuran
  en `models.conf` (`API_MODEL`, `WEB_MODEL`, `CLI_MODEL`) y `./llm` arranca
  `llama-server` con el que corresponda, reiniciando si el cargado no coincide.
  Para ajustar capas/contexto usa las variables `NGL`, `CTX` y `BATCH`
  (p. ej. `NGL=20 ./llm web`).
- **The Qwen3-30B profile is intentionally conservative.** `-ngl auto` puts as
  many layers as fit in VRAM and leaves the rest in CPU/RAM; context 32768 and
  batch 256 limit additional memory use. The server uses `SLOTS=1` by default
  so a single request can use the full context. If startup still runs out of
  VRAM, pass an explicit lower layer count, e.g. `NGL=20 ./llm cli`.
  Lowering `ngl` makes it slower but moves more layers to RAM.
- **Maximum useful context is 40960 tokens.** The default GGUFs have a training
  context of 40960; `llama.cpp` caps `n_ctx` to that value even if you set
  `CTX` higher. For prompts near that limit the 30B model is very slow because
  the KV cache does not fit in 16 GB VRAM; use the lighter 14B model instead:
  `MODEL=$HOME/Proyectos/llama/models/Qwen3-14B-Q5_K_M.gguf CTX=40960 ./llm cli`.
- **SearXNG must have the `json` format enabled**, or `web_search.py` gets a
  403. It is enabled in `searxng/core-config/settings.yml`
  (`search.formats: [html, json]`). That dir is bind-mounted to
  `/etc/searxng/`, so after editing `settings.yml` run
  `docker compose restart core` to apply.
- **Open WebUI also uses SearXNG** for its native web search. The same
  `searxng/core-config/settings.yml` must keep `image_proxy: true` if you want
  image thumbnails in Open WebUI. In `./llm web` mode, the container reaches
  SearXNG through `host.docker.internal`, so `searxng/.env` must bind
  SearXNG to `0.0.0.0` (not `127.0.0.1`).
- **Ports are configurable in `searxng/.env`** (`SEARXNG_PORT=8081`,
  `SEARXNG_HOST=127.0.0.1`). If you change them, also update the hardcoded
  `SEARXNG_URL` in `web_search.py` and `LLAMA_BASE_URL`/port in `agent.py`.
  Los puertos también se pueden cambiar con variables de entorno al invocar
  `./llm`: `LLAMA_PORT`, `SEARXNG_PORT`, `API_PORT`, `WEBUI_PORT`. La API usa
  `LLAMA_URL` (default `http://127.0.0.1:8080`) para hablar con llama-server.
  En modo `api` escucha en `0.0.0.0` y, si se define `API_KEY`, exige el header
  `Authorization: Bearer <API_KEY>`.
- **`fetch_url.py` truncates page text to `MAX_CONTENT_LENGTH` chars**
  (env var, default 12000; invalid values fall back to 12000). It accepts
  `text/html`, `application/xhtml+xml`, `text/plain` and `application/pdf`
  (the latter only if `pdftotext` is available in PATH).
- **`user_profile.md` is read by `agent/agent.py` and injected into the
  system prompt.** Edit it to set language, region, units, and basic facts
  about you. The agent uses it to adapt responses and searches.
- **Open WebUI's default system prompt includes Markdown formatting and web-search
  instructions.** Defined in `open-webui/docker-compose.yml`
  (`DEFAULT_INTERFACE_SETTINGS`), it asks for lists, concise headings, fenced code
  blocks, and `[title](url)` links when they improve readability, and tells the
  model to use the `search_web` and `fetch_url` tools directly (without asking
  permission) when web search is enabled.
- **Token usage is shown with the *Token Usage & Cost Display* filter.** It is
  installed as a global Open WebUI Function (`Admin Panel → Functions`) and reads
  the normalized `usage` reported by llama-server. The model must have the
  **Usage** capability enabled (`Workspace → Models → Capabilities`) for token
  counts to appear; local models report no monetary cost.
- **Open WebUI talks directly to llama-server in `./llm web`.** Docker
  containers on Linux cannot reach `127.0.0.1` of the host, so `./llm web`
  starts llama-server on `0.0.0.0:8080`. The Open WebUI compose uses
  `host.docker.internal:8080` plus `extra_hosts` to reach it. This exposes
  llama-server to the LAN while the mode is active; accept only on trusted
  networks.
- **Open WebUI downloads an embedding model on first start.** It fetches
  `sentence-transformers/all-MiniLM-L6-v2` from Hugging Face, so the UI may
  be unresponsive for a few minutes until the download finishes.
- **OpenCode usa `opencode.json` del repo.** El proveedor `llama` apunta a
  llama-server (`http://127.0.0.1:8080/v1`) y el modelo seleccionado es
  `llama/qwen3-coder`. La API ignora el campo `model` (lo hace también
  llama-server), así que el valor sirve solo para que OpenCode pueda dirigir
  las peticiones. La primera vez selecciona el modelo con `/models` o
  `opencode models`.
- **Plan B con MCP disponible.** Si el proveedor personalizado no funciona
  bien (por ejemplo, problemas de tool calling con el modelo local), existe
  un fallback en `mcp/web_search.py` y `mcp/fetch_url.py` que expone las
  herramientas como servidores MCP. Ver sección "OpenCode" más abajo.

## OpenCode

La configuración de `opencode.json` apunta OpenCode directamente a
llama-server (`http://127.0.0.1:8080/v1`) y le da acceso a la búsqueda web
local a través del servidor MCP `mcp/web_search.py`. OpenCode orquesta el
bucle de herramientas: decide cuándo buscar, cuándo leer archivos, cuándo
ejecutar un comando, etc.

Para que esto funcione, `./llm api` arranca llama-server con
`Qwen3-Coder-30B-A3B-Instruct.Q4_K_M` y una ventana de contexto de 32768
tokens. El modelo Coder sigue los esquemas de tool calls mucho mejor que el
modelo de chat general y es el que la comunidad usa con agentes locales.

```bash
# Desde la raíz del repo, donde se encuentra opencode.json.
./llm api

# En otra terminal:
opencode run "¿Qué novedades hay hoy sobre inteligencia artificial?"
```

La primera vez puede ser necesario seleccionar el modelo:

```bash
opencode models   # o /models dentro del TUI
```

Elige `llama/qwen3-coder`. Si quieres que busque información actual,
indícalo explícitamente en el prompt (por ejemplo, "busca en la web
primero"); de lo contrario OpenCode puede no invocar `web_search`.

### Cambiar el modelo de OpenCode

El perfil de OpenCode está en `opencode.json`. Si cambias `API_MODEL` en
`models.conf` y quieres que OpenCode muestre el nuevo modelo:

1. Actualiza `"model"` con el nombre simbólico que quieras.
2. Añade o edita la entrada correspondiente bajo
   `"providers" → "llama" → "models"`.
3. Mantén `"modelID": "local-model"` porque llama-server ignora ese campo.

Si solo cambias el GGUF pero conservas el nombre `qwen3-coder` en OpenCode,
modifica solo `API_MODEL` en `models.conf` y reinicia `./llm api`.

### Volver al modelo de chat general

Si prefieres usar el Qwen3-30B general para CLI/Open WebUI, usa los modos
`cli` o `web` (configurables en `models.conf`) o arranca con:

```bash
MODEL="$HOME/Proyectos/llama/models/Qwen3-30B-A3B-Q4_K_M.gguf" ./llm cli
```

OpenCode seguirá conectándose a llama-server, así que elige el modelo Coder
cuando vayas a programar con OpenCode.

## Files to ignore / handle with care

- **`scripts/alacritty/` is an unrelated nested git repository, not tracked by
  this repo** (`git ls-files scripts/alacritty` is empty) and referenced
  nowhere. Ignore it — don't search, build, or edit it. It will otherwise
  dominate repo-wide greps with thousands of Rust files.
- **`Clave.txt` is the SearXNG `secret_key`**, duplicated verbatim as
  `server.secret_key` in `searxng/core-config/settings.yml`. It is a committed
  secret: don't paste it into logs/output, and if you rotate it, update both
  places.
- `.gitignore` now ignores `.venv/` and Python cache files. Only
  `agent/__pycache__/*.pyc` was committed historically; avoid adding more
  build artifacts to git.

## Conventions

- **`PLAN.md` is the project roadmap.** It lists phases 0-4 with concrete
  steps and which are done; each phase is meant to run in its own session.
  Check it before starting feature work and update its status after
  completing a phase.
- Single `main` branch with an `origin` remote; commit directly, no PR flow.
- Comments, prompts, and CLI messages are written in Spanish — match that when
  editing this code.

# PLAN.md — Hoja de ruta de llm-web

Objetivo final: complementar el LLM local con búsqueda web y exponerlo de tres
formas: (1) API consumible por otras aplicaciones, (2) modelo local usable en
OpenCode, (3) chat tipo ChatGPT desde el navegador.

Cada fase es independiente y verificable. Están pensadas para ejecutarse en
conversaciones separadas: lee `AGENTS.md` + este archivo y empieza por la
primera fase no marcada como hecha.

## Contexto

- Hardware: i7-8700, 16 GB VRAM, 32 GB RAM (~23 GB libres con el 30B cargado).
- Servicios: llama-server en `127.0.0.1:8080` (perfiles en `scripts/`), SearXNG
  en `127.0.0.1:8081` (Docker, ver `README.md`).
- El agente CLI (`agent/agent.py`) ya funciona: bucle con tools `web_search` y
  `fetch_url`, auto-detección del modelo vía `/v1/models`.

## Decisiones ya tomadas (no rediscutir salvo motivo)

- **API compatible con OpenAI** (`POST /v1/chat/completions`) como pieza
  central: desbloquea los tres objetivos con una sola pieza.
- **FastAPI + venv**: se aceptan dependencias para la API (en `.venv/`), el
  resto del proyecto sigue siendo stdlib puro.
- **Navegador: Open WebUI** en Docker (opción sin código propio).
- **OpenCode**: primero probar la API como proveedor personalizado (solo
  config); plan B: llama-server directo + tools web vía MCP.
- **Sin API key** mientras todo escuche en `127.0.0.1`. Se añade en la Fase 4,
  al exponer el servidor a la red local.
- **Sin llama-swap de momento**: el usuario elige el perfil de modelo al
  arrancar. La API tendrá el backend configurable (`LLAMA_URL`) para no
  bloquear esa opción en el futuro.
- **`MAX_CONTENT_LENGTH` por variable de entorno** con defecto razonable en
  código; no se ata al perfil de modelo (las variables de entorno no viajan
  entre terminales).

## Fase 0 — Consolidar el agente ✅ HECHA (2026-10-15)

1. Contextos por defecto: 14B → 16384, 30B → 8192 (en `scripts/`).
2. `MAX_CONTENT_LENGTH` en `fetch_url.py` configurable por entorno,
   defecto 12000.
3. `agent.py` importa `search()`/`fetch()` directamente en vez de lanzar
   subprocesos; los CLIs de las tools se mantienen.
4. Verificación: agente CLI end-to-end con el 30B activo.

## Fase 1 — API FastAPI ✅ HECHA (2026-10-15)

1. Crear `.venv` en la raíz del repo e instalar `fastapi` + `uvicorn`
   (únicas dependencias nuevas del proyecto). Añadir `.venv/` a un
   `.gitignore` nuevo (hoy no existe `.gitignore`).
2. `server/main.py`:
   - `POST /v1/chat/completions`: ejecuta el bucle agente actual (mismo
     system prompt, mismas tools, misma auto-detección de modelo).
     Importar `agent/agent.py` como módulo (p. ej. añadiendo `agent/` a
     `sys.path`); no duplicar la lógica.
   - `GET /v1/models`: proxy de la respuesta de llama-server (los clientes
     lo necesitan para listar el modelo).
   - Backend configurable con `LLAMA_URL` (defecto `http://127.0.0.1:8080`).
   - Escuchar en `127.0.0.1:8090`.
3. Arranque de la API a través del script unificado `./llm api`.
4. Primero respuesta completa; **streaming (SSE) como último paso** de la
   fase (la UX "escribe en vivo" la necesitará Open WebUI).
5. Verificación: `curl` al endpoint con una pregunta que fuerce búsqueda
   web; comprobar que responde JSON OpenAI válido.

## Fase 2 — Navegador: Open WebUI ✅ HECHA (2026-10-15)

1. Servicio Open WebUI en Docker (compose nuevo en `open-webui/`).
2. Configurado contra la API de la Fase 1 por defecto
   (`http://host.docker.internal:8090/v1`).
3. Verificación: chat en el navegador (`http://localhost:3000`) que usa
   búsqueda web cuando se le pregunta algo actual.

## Fase 3 — OpenCode ✅ HECHA (2026-10-20)

1. Registrar la API como proveedor personalizado en `opencode.json`
   (baseURL `http://127.0.0.1:8090/v1`). Probar calidad real.
2. Si no va fino, plan B: OpenCode apuntando directo a llama-server +
   tools web como servidores MCP.
3. Decidir con datos; documentar la opción final en `AGENTS.md`.

Realizado:
- Creado `opencode.json` con el proveedor `llm-web` apuntando a la API local.
- Creados `mcp/web_search.py` y `mcp/fetch_url.py` como servidores MCP stdio
  (stdlib puro) para el plan B.
- Documentada la opción recomendada (A: API personalizada) y el fallback
  (B: llama-server directo + MCP) en `AGENTS.md`.
- Actualizado `README.md` con la sección de OpenCode.

## Simplificación — Script unificado `./llm` ✅ HECHA (2026-10-21)

1. Unificar arranque/parada en un solo script `./llm` con comandos
   `cli`, `api`, `web`, `stop` y `status`.
2. Eliminar los scripts individuales de arranque y el perfil de 14B;
   mantener solo Qwen3-30B.
3. Añadir modo interactivo a `agent/agent.py` (sin argumentos) para usarlo
   desde `./llm cli`.
4. Actualizar `README.md` y `AGENTS.md` con el nuevo flujo de uso.

Realizado:
- Creado `./llm` que gestiona llama-server, SearXNG, API y Open WebUI.
- Eliminados `scripts/start_llm_server_qwen14b.sh`,
  `scripts/start_llm_server_qwen30b.sh`, `scripts/start_agent_api.sh`,
  `scripts/start_open_webui.sh` y `scripts/stop_llm_server.sh`.
- `agent/agent.py` entra en modo interactivo cuando no recibe argumentos.
- Documentación actualizada en `README.md` y `AGENTS.md`.

## Experiencia web ChatGPT-like — P0-A: quick wins del agente ✅ HECHA (2026-11-13)

Archivos: `agent/agent.py`, `agent/web_search.py`, `agent/fetch_url.py`,
`server/main.py`, `llm`.

1. Fecha actual en el system prompt (`system_prompt()` en runtime).
2. Subir límites de generación: `AGENT_MAX_TOKENS` (default 3072),
   `AGENT_MAX_ITERATIONS` (default 5), `PREDICT` para llama-server (default
   4096, antes fijo a 2048).
3. Streaming real de la respuesta final en la API y en CLI.
4. Citas estilo Perplexity/Kimi (inline markdown + sección `### Fuentes`).
5. Tool calls estructurados en paralelo (`concurrent.futures`) manteniendo
   el orden requerido por llama.cpp.
6. `web_search` más potente: parámetro `time_range` y `SEARCH_LANGUAGE`.
7. `fetch_url` más robusto: soporte PDF opcional con `pdftotext`.

Verificación:
- `./llm cli`: "¿qué día es hoy?" → fecha correcta sin buscar.
- `./llm cli`: "última versión estable de Python" → usa búsqueda, cita con
  enlaces markdown y sección Fuentes; respuesta no cortada a 1024 tokens.
- `curl -N -X POST :8090/v1/chat/completions -d '{"stream":true,...}'`
  → los chunks llegan progresivamente.
- `python3 agent/web_search.py "noticias IA"` y
  `python3 agent/fetch_url.py <url>` siguen funcionando standalone.

## Experiencia web ChatGPT-like — P0-B: Open WebUI nativo ✅ HECHA (2026-11-13)

Archivos: `open-webui/docker-compose.yml`, `llm`,
`searxng/core-config/settings.yml`, `README.md`, `AGENTS.md`.

1. Open WebUI apunta directamente a llama-server (`:8080/v1`) y activa la
   búsqueda web nativa contra SearXNG.
2. `./llm web` ya no arranca la API; llama-server escucha en `0.0.0.0` en
   modo web con aviso de exposición LAN.
3. Imagen fijada a `ghcr.io/open-webui/open-webui:v0.12.5` con workaround
   `ENABLE_PYODIDE_FILE_PERSISTENCE=true` para el issue #26390.
4. `image_proxy: true` en SearXNG.
5. Documentación actualizada con los pasos de system prompt en Open WebUI.

Verificación manual (2026-11-29):
- ✅ `image_proxy: true` confirmado en `searxng/core-config/settings.yml:15`.
- ✅ SearXNG arrancó con ese valor (contenedor iniciado el 2026-11-29 con la
  configuración actual), por lo que no ha sido necesario reiniciar.
- ✅ `./llm status` indica que llama-server, SearXNG y Open WebUI están activos.

## Experiencia web ChatGPT-like — P1: intérprete, documentos, voz y personalización ✅ HECHA (2026-11-13)

Archivos: `open-webui/docker-compose.yml`, `README.md`.

1. Intérprete de código (Pyodide) en Open WebUI (`ENABLE_CODE_INTERPRETER=true`
   y workaround `ENABLE_PYODIDE_FILE_PERSISTENCE=true` para el issue #26390).
2. Documentar RAG de documentos (subir PDF/MD/TXT o usar `#`).
3. STT/TTS del navegador (Web Speech API).
4. Personalización de producto (`WEBUI_NAME=LLM Local`,
   `ENABLE_COMMUNITY_SHARING=false`).

Verificación:
- Intérprete ejecuta Python en el navegador.
- Subir un PDF y preguntar por su contenido con citas.
- Botones de micrófono/lectura funcionan en el navegador.

## Fase 4 — Red local ✅ HECHA (2026-11-29)

1. API key por header `Authorization: Bearer ...` validada en FastAPI y
   configurada con la variable de entorno `API_KEY`.
2. `./llm api` escucha en `0.0.0.0` para acceso desde la red local.
3. Verificación: acceso desde la misma WiFi.

Archivos: `server/main.py`, `llm`, `README.md`, `AGENTS.md`.

## Trabajo futuro (P2/P3)

- Pipe de Open WebUI con `__event_emitter__` para traza visible del agente
  propio si algún día se quiere en web.
- Modo "deep research" (multi-query planificada + síntesis con citas).
- Caché de búsquedas/fetches con TTL (stdlib `shelve`).
- Memoria a largo plazo de Open WebUI.
- Tailscale (HTTPS + móvil como PWA).
- Visión (VLM pequeño) y Whisper local.

# llm-web

Agente web local basado en LLM. Un bucle agente en Python (solo biblioteca
estándar, sin dependencias) que consulta un modelo local servido por
[llama.cpp](https://github.com/ggml-org/llama.cpp) y puede buscar en internet
a través de una instancia local de [SearXNG](https://docs.searxng.org/).

Todo se gestiona con un único script: **`./llm`**.

## Arquitectura

| Componente | Descripción |
| --- | --- |
| `./llm` | Script único para arrancar/parar el stack en los modos de uso. |
| `agent/agent.py` | Bucle principal para CLI/API: envía la pregunta al LLM con dos herramientas (`web_search` y `fetch_url`), ejecuta las llamadas (incluidas en paralelo) y devuelve la respuesta final con citas markdown. |
| `agent/web_search.py` | CLI que busca en SearXNG y devuelve los resultados en JSON. Soporta `time_range` y `SEARCH_LANGUAGE`. |
| `agent/fetch_url.py` | CLI que descarga una página, la convierte a texto (máx. 12000 caracteres por defecto, configurable con `MAX_CONTENT_LENGTH`) y devuelve JSON. Soporta PDF opcionalmente si existe `pdftotext`. |
| `searxng/` | SearXNG en Docker Compose, en `http://127.0.0.1:8081` (puerto configurable en `searxng/.env`). |
| `server/main.py` | API compatible con OpenAI (`/v1/chat/completions` y `/v1/models`) que expone el agente para OpenCode y otras apps. |
| `open-webui/` | Open WebUI en Docker. En modo `./llm web` habla **directamente con llama-server** (`:8080/v1`) y usa la búsqueda web nativa de Open WebUI contra SearXNG. |
| `opencode.json` | Configuración de OpenCode para usar llama-server directamente y la búsqueda web local como MCP. |
| `mcp/web_search.py` | Servidor MCP con la herramienta `web_search` (plan B). |
| `mcp/fetch_url.py` | Servidor MCP con la herramienta `fetch_url` (plan B). |

El agente detecta automáticamente el modelo cargado consultando
`/v1/models` del servidor, así que **no hay que editar ningún nombre de
modelo en el agente**. Los modelos que usa cada modo se configuran en
[`models.conf`](models.conf):

```bash
API_MODEL=Qwen3-Coder-30B-A3B-Instruct.Q4_K_M.gguf   # ./llm api
WEB_MODEL=Qwen3-30B-A3B-Q4_K_M.gguf                  # ./llm web
CLI_MODEL=Qwen3-30B-A3B-Q4_K_M.gguf                  # ./llm cli
```

Puedes cambiar `MODELS_DIR` si tus GGUF están en otro sitio. Para una
selección puntual sin editar el fichero, usa `MODEL=/ruta/modelo.gguf`.

## Requisitos

- Python 3 (solo biblioteca estándar para el agente; `.venv` con `fastapi` + `uvicorn` para la API).
- Docker Compose (para SearXNG y Open WebUI).
- llama.cpp compilado y el modelo GGUF en `~/Proyectos/llama/models/`
  (ver las rutas dentro de `./llm`).

## Uso rápido

```bash
./llm cli      # Terminal interactiva
./llm cli-long # Terminal interactiva para contextos largos (14B, CTX=40960)
./llm api      # Solo API (modelo Coder, para OpenCode u otras apps)
./llm web      # Navegador con Open WebUI (modelo de chat general)
./llm web-long # Navegador con Open WebUI para contextos largos (14B, CTX=40960)
./llm models   # Listar modelos configurados y disponibles
./llm status   # Ver qué está corriendo
./llm stop     # Parar todo
```

Cada comando arranca solo los servicios que necesita, espera a que estén
listos y reutiliza los que ya estén corriendo. Los modos `api` y `web` se
quedan en primer plano; presiona `Ctrl+C` para detener todo.

| Modo | Servicios levantados | Modelo por defecto |
| --- | --- | --- |
| `cli` | llama-server + SearXNG + agente interactivo | Qwen3-30B-A3B-Q4_K_M |
| `cli-long` | llama-server + SearXNG + agente interactivo | Qwen3-14B-Q5_K_M |
| `api` | llama-server + SearXNG + API en `0.0.0.0:8090` | Qwen3-Coder-30B-A3B |
| `web` | llama-server (`0.0.0.0`) + SearXNG + Open WebUI | Qwen3-30B-A3B-Q4_K_M |

> **Nota de seguridad:** en modo `web` llama-server escucha en `0.0.0.0`
> sin autenticación, por lo que cualquier dispositivo de la LAN puede
> alcanzarlo mientras esté activo. En modo `api` la API también escucha en
> `0.0.0.0` y puede protegerse definiendo `API_KEY`. Es aceptable en una red
> doméstica; Tailscale u otra solución de acceso remoto seguro queda como
> trabajo futuro.

## Puesta en marcha

### 1. Terminal interactiva

```bash
./llm cli
```

Aparecerá un prompt `>`. Escribe tu pregunta y el agente responderá,
usando búsqueda web cuando sea necesario. Mantiene el historial de la
conversación hasta que salgas o uses `/clear`.

Ejemplo de sesión:

```text
> ¿Cuál es la última versión estable de Python?
La última versión estable de Python es...

> /clear
Historial borrado.

> /quit
```

Comandos disponibles dentro del chat:

- `/quit` o `/salir`: cerrar.
- `/debug`: alternar traza detallada.
- `/clear`: borrar el historial de la conversación.

También puedes seguir usando el agente en modo "una sola pregunta":

```bash
python3 agent/agent.py "¿Cuál es la última versión estable de Python?"
python3 agent/agent.py --debug "pregunta"   # traza detallada en stderr
```

### 2. API OpenAI-compatible

```bash
./llm api
```

La API escuchará en todas las interfaces (`0.0.0.0:8090`). Si defines
`API_KEY`, los clientes deben incluir el header `Authorization: Bearer`.

```bash
# Sin clave
./llm api

# Con clave
API_KEY=tu-clave-segura ./llm api
```

Prueba rápida:

```bash
# Sin API_KEY
curl -s http://127.0.0.1:8090/v1/models | python3 -m json.tool
curl -s -X POST http://127.0.0.1:8090/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"¿Qué hora es?"}]}' | python3 -m json.tool

# Con API_KEY
curl -s http://127.0.0.1:8090/v1/models \
  -H 'Authorization: Bearer tu-clave-segura' | python3 -m json.tool
curl -s -X POST http://127.0.0.1:8090/v1/chat/completions \
  -H 'Authorization: Bearer tu-clave-segura' \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"¿Qué hora es?"}]}' | python3 -m json.tool
```

Streaming:

```bash
curl -N -X POST http://127.0.0.1:8090/v1/chat/completions \
  -H 'Authorization: Bearer tu-clave-segura' \
  -H 'Content-Type: application/json' \
  -d '{"stream":true,"messages":[{"role":"user","content":"hola"}]}'
```

Presiona `Ctrl+C` en el terminal de `./llm api` para detener todo.

### 3. Interfaz web con Open WebUI

```bash
./llm web
```

Abre `http://localhost:3000` en el PC, crea la cuenta de administrador la
primera vez y empieza a chatear. `./llm web` también muestra la URL para
acceder desde el móvil u otro dispositivo de la misma WiFi
(`http://<IP-local>:3000`). Open WebUI se conecta **directamente a llama-server**
(`http://host.docker.internal:8080/v1`) y usa la búsqueda web nativa contra
SearXNG, por lo que verás el indicador "buscando…" y fuentes clicables en el
panel de citas.

> **Tokens consumidos:** para ver el uso de tokens de cada respuesta en la
> interfaz, se usa el filtro **Token Usage & Cost Display**. Se instala como
> Function/Filter global en Open WebUI (`Admin Panel → Functions`) y el modelo
> debe tener la capacidad **Usage** activa (`Workspace → Models → Capabilities`)
> para que `llama-server` reporte el consumo. En modelos locales no aparece
> coste monetario.

El system prompt por defecto ya incluye español, unidades métricas y formato
Markdown. Si quieres reglas más estrictas de fuentes o un tono diferente, crea
un modelo de workspace la primera vez:

1. Workspace → Models → Create a model.
2. Base model: el modelo local cargado.
3. System prompt en español que incluya `{{CURRENT_DATE}}`, instrucciones de
   formato Markdown, uso directo de `search_web` y `fetch_url` cuando la
   búsqueda web esté disponible (sin pedir permiso) y reglas como: priorizar
   fuentes oficiales, no inventar y cerrar con `### Fuentes`.
4. Admin → Settings → Web Search: asegúrate de que el toggle está ON y de que
   **Require confirmation before searching** esté desactivado.

> **Nota:** si la cuenta se creó antes de este cambio, los ajustes por defecto
> pueden estar guardados en la base de datos. En ese caso, edita el system
> prompt en **Workspace → Models** o crea un nuevo modelo.

> **Nota:** la primera vez que arrancas Open WebUI descarga un modelo de
> embeddings desde Hugging Face, lo que puede tardar varios minutos. Hasta
> entonces la interfaz puede no responder.

#### Búsqueda de imágenes

El proxy de imágenes de SearXNG está activado (`image_proxy: true` en
`searxng/core-config/settings.yml`). Si editas el fichero, reinicia el
contenedor:

```bash
cd searxng && docker compose restart core
```

#### Recuperar el acceso a Open WebUI

Si olvidas la contraseña del administrador, no hace falta borrar el volumen ni
perder los chats:

```bash
./llm webui-reset
```

El comando pide una contraseña nueva, la guarda en la base de datos SQLite de
Open WebUI y conserva usuarios, conversaciones y ajustes. Si Open WebUI está
corriendo, lo detiene temporalmente, actualiza el hash bcrypt del usuario
administrador y lo vuelve a arrancar. Entra con el email que imprime el
comando (en esta instalación, `admin@localhost`) y la contraseña que acabas
de escribir en el terminal, no con la que recuerde el navegador.

### 4. Intérprete de código, documentos y voz

Open WebUI incluye estas capacidades sin servidores adicionales:

- **Intérprete de código:** ejecuta Python en el navegador con Pyodide
  (sandbox local). Pregunta algo como "calcula los primos menores que 100
  con Python".
- **Documentos (RAG):** arrastra un PDF, MD o TXT al chat (o usa `#` para
  seleccionar un archivo) y pregúntale por su contenido. El primer arranque
  descarga el modelo de embeddings `all-MiniLM-L6-v2` desde Hugging Face.
  El contexto del modelo web es 32768 tokens; documentos grandes se dividen
  en chunks automáticamente.
- **Voz:** los botones de micrófono y altavoz usan la Web Speech API del
  navegador, sin depender de Whisper ni TTS locales.

### 5. OpenCode

El archivo `opencode.json` configura OpenCode para que hable directamente con
llama-server (`http://127.0.0.1:8080/v1`) y use la búsqueda web local a través
de un servidor MCP (`mcp/web_search.py`). OpenCode es el que decide cuándo
buscar, leer archivos o ejecutar comandos.

```bash
# Desde la raíz del repo, donde está opencode.json.
# El comando arranca llama-server con el modelo Coder y SearXNG.
./llm api

# En otra terminal, con los servicios en marcha:
opencode run "¿Cuál es la última versión estable de Python?"
```

La primera vez selecciona el modelo:

```bash
opencode models   # o /models dentro del TUI
```

Elige `llama/qwen3-coder`. Si quieres que busque información actual,
indícalo explícitamente en el prompt (por ejemplo, "busca en la web
primero"); de lo contrario OpenCode puede no invocar `web_search`.

#### Cambiar el modelo de OpenCode

`opencode.json` contiene el nombre simbólico del modelo que OpenCode muestra
y usa. Si cambias `API_MODEL` en `models.conf` y quieres que OpenCode refleje
el nuevo modelo:

1. Edita `opencode.json`:
   - `"model": "llama/<nombre-simbólico>"` (el que usará OpenCode por defecto).
   - En `"providers" → "llama" → "models"`, añade o reemplaza la entrada con
     el `<nombre-simbólico>` elegido y ajusta `"name"` para que sea legible.
   - `"modelID"` debe seguir siendo `"local-model"`, ya que llama-server
     ignora el campo y sirve el GGUF que tenga cargado.

2. Si solo quieres cambiar el GGUF subyacente pero conservar el modelo
   `qwen3-coder` en OpenCode, modifica solo `API_MODEL` en `models.conf` y
   reinicia con `./llm api`.

Si quieres que OpenCode busque información actual, indícalo en el prompt
(por ejemplo, "busca en la web primero"). De lo contrario puede no invocar
`web_search`.

### 5. Parar los servicios

```bash
./llm stop
```

También puedes consultar el estado en cualquier momento:

```bash
./llm status
```

## Personalización

Puedes cambiar puertos, rutas y parámetros del modelo mediante variables de
entorno:

```bash
# Cambiar puertos
LLAMA_PORT=8080 SEARXNG_PORT=8081 API_PORT=8090 WEBUI_PORT=3000 ./llm web

# Reducir carga de VRAM (mueve capas a RAM)
NGL=20 CTX=4096 ./llm cli

# Límite de tokens generados (por defecto 3072)
AGENT_MAX_TOKENS=2048 ./llm cli

# Máximo de iteraciones con herramientas (por defecto 5)
AGENT_MAX_ITERATIONS=3 ./llm cli

# Contexto largo: usar el modo cli-long (14B, CTX=40960)
./llm cli-long

# Equivalente manual con otro modelo ligero
MODEL=$HOME/Proyectos/llama/models/Qwen3-8B-Q4_K_M.gguf CTX=40960 ./llm cli

# Idioma de búsqueda por defecto
SEARCH_LANGUAGE=es ./llm cli

# Rutas alternativas
MODEL=/ruta/al/modelo.gguf LLAMA_SERVER=/ruta/a/llama-server ./llm api
```

Variables disponibles:

- `LLAMA_PORT`, `SEARXNG_PORT`, `API_PORT`, `WEBUI_PORT`: puertos de cada
  servicio.
- `NGL`: capas offload a GPU (`auto` por defecto; baja el número si te quedas
  sin VRAM).
- `CTX`: tamaño de contexto. Por defecto 32768; el máximo útil es **40960**
  (los GGUF de Qwen3 están entrenados a ese valor y `llama.cpp` capea `n_ctx`
  aunque se pida más).
- `BATCH`: batch size (por defecto 256).
- `PREDICT`: máximo de tokens generados por llama-server (por defecto 4096;
  antes estaba fijo a 2048).
- `SLOTS`: número de slots paralelos (por defecto 1). Con `SLOTS=1` una sola
  petición puede usar todo el contexto.
- `MODEL`: ruta completa al GGUF; sobrescribe el modelo del modo que estés
  lanzando.
- `LLAMA_SERVER`: ruta al binario `llama-server`.
- `AGENT_MAX_TOKENS`: límite de tokens de respuesta del agente (por defecto
  3072).
- `AGENT_MAX_ITERATIONS`: iteraciones máximas del bucle de herramientas (por
  defecto 5).
- `SEARCH_LANGUAGE`: idioma por defecto de `web_search` (por defecto `all`).
- `MAX_CONTENT_LENGTH`: longitud máxima del texto extraído por `fetch_url`
  (por defecto 12000).
- `USER_PROFILE`: ruta alternativa al fichero de perfil de usuario (por
  defecto `user_profile.md` en la raíz del repo).

## Perfil de usuario

El fichero [`user_profile.md`](user_profile.md) guarda datos básicos sobre ti
(idioma, región, unidades, ciudad, intereses...). El agente lo lee
automáticamente y lo añade al system prompt, así que:

- Responde siempre en español (castellano).
- Usa unidades métricas (°C, km/h, kg, €).
- Adapta búsquedas de clima, noticias, eventos, etc., a tu región.

Edita `user_profile.md` con tus datos reales. Por ejemplo, si añades tu
ciudad, una pregunta como "¿qué tiempo hace?" buscará en tu zona sin que
tengas que repetirla.

### Open WebUI

El system prompt por defecto ya está configurado para responder en español,
usar unidades métricas, formatear con Markdown y utilizar `search_web` y
`fetch_url` directamente cuando la búsqueda web esté activada (sin pedir
permiso). Si quieres añadir datos personales (nombre, ciudad, intereses),
añádelos al system prompt en **Workspace → Models** o edita la variable
`DEFAULT_INTERFACE_SETTINGS` del `docker-compose.yml`; `user_profile.md` solo
lo lee el agente CLI/API.

Para memoria automática de conversaciones, activa **Memory** en
**Admin → Settings → Memory**. Open WebUI recordará datos útiles y los
reutilizará en futuros chats.

Para cambiar modelos de forma permanente, edita `models.conf` en lugar de
usar `MODEL`.

El modo `cli-long` existe precisamente para contextos cercanos a 40960 tokens:
el modelo 30B es muy lento con tanta ventana porque el KV cache no cabe en
16 GB de VRAM, mientras que el 14B Q5_K_M permite usar el contexto máximo de
forma fluida. Puedes ajustar el modelo ligero con `CLI_LONG_MODEL` en
`models.conf`.

Si cambias `SEARXNG_PORT`, recuerda actualizar también `searxng/.env` y
`agent/web_search.py`.

> **Open WebUI y SearXNG:** en modo `web`, Open WebUI corre dentro de un
> contenedor Docker y debe poder alcanzar SearXNG. Por eso `searxng/.env`
> usa `SEARXNG_HOST=0.0.0.0` (no `127.0.0.1`), para que el puerto esté
> accesible desde `host.docker.internal`.

## Herramientas por separado

Las herramientas siguen funcionando como CLIs independientes:

```bash
python3 agent/web_search.py "consulta"
python3 agent/fetch_url.py "https://ejemplo.com"
```

`web_search.py` acepta `SEARCH_LANGUAGE` desde el entorno. `fetch_url.py`
lee `MAX_CONTENT_LENGTH` y, si el servidor devuelve un PDF y existe
`pdftotext` en PATH, extrae el texto sin añadir dependencias Python.

## Notas

- La configuración de SearXNG vive en `searxng/core-config/settings.yml`
  (montado en `/etc/searxng/` del contenedor). El formato de respuesta `json`
  debe estar habilitado ahí o las búsquedas del agente fallarán con 403.
  Tras editar el archivo: `cd searxng && docker compose restart core`.
- `Clave.txt` contiene el `secret_key` de SearXNG (el mismo valor aparece en
  `settings.yml`). Es un secreto: si se rota, hay que actualizar ambos sitios.
- En modo `web`, Open WebUI utiliza su propia búsqueda web nativa contra
  SearXNG. El agente propio (`agent/`) se encarga de la búsqueda en CLI y API.
- Los logs de los servicios en background se guardan en
  `/tmp/opencode/llm-web/logs/`:
  - `llama.log` para `llama-server`.
  - `api.log` para la API.
- Los archivos PID se guardan en `/tmp/opencode/llm-web/pids/`; sirven a
  `./llm stop` para detener `llama-server` y la API.

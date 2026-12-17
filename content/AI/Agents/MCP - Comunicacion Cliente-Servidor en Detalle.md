---
tags: [mcp, ai, agents, protocol, json-rpc, http, learning]
created: 2026-12-09
updated: 2026-12-17
---

# MCP en detalle: arquitectura y comunicaciones Cliente–Servidor

> Arriba: [[AI/Agents/Agents|AI Agents & Workflows]] · Referencia general: [[AI/Agents/MCP|MCP — Model Context Protocol]] · Comparativa: [[AI/Agents/Code Mode vs MCP|Code Mode vs MCP]]

> [!summary] Idea clave
> **MCP (Model Context Protocol)** es un protocolo cliente-servidor basado en **JSON-RPC 2.0** que estandariza cómo una aplicación de IA descubre y ejecuta herramientas (`Tools`), lee datos (`Resources`) y carga plantillas (`Prompts`) en servidores externos.
> **El LLM nunca habla directamente con el servidor MCP:** siempre habla con el **Host** (la app de chat/IDE), que traduce las peticiones del modelo a llamadas JSON-RPC a través de un **Cliente MCP**.

---

## 1. Los 4 actores reales (y quién habla con quién)

Muchas veces se dice "el modelo llama al servidor MCP", pero en realidad hay **cuatro piezas** bien separadas:

```mermaid
flowchart LR
    U[Usuario] <--> H
    subgraph Host["MCP Host (App móvil, IDE, Chat)"]
        H["Orquestador / Agent Loop<br/>Gestiona historial, permisos y UI"]
        C1["Cliente MCP #1"]
        C2["Cliente MCP #2"]
        H <--> C1
        H <--> C2
    end
    H <-->|"API del modelo<br/>(mensajes + tool_use)"| LLM["LLM<br/>(razona y decide qué tool pedir)"]
    C1 <-->|"JSON-RPC 2.0<br/>(stdio)"| S1["Servidor MCP Local<br/>(subproceso)"]
    C2 <-->|"JSON-RPC 2.0<br/>(Streamable HTTP / HTTPS)"| S2["Servidor MCP Remoto<br/>(servicio HTTP)"]
    S1 --> D1[(Archivos / Git / CLI)]
    S2 --> D2[(BD / API / Vault)]
```

| Actor | Qué hace exactamente | Qué **NO** hace |
|---|---|---|
| **LLM** | Lee el prompt y las definiciones de herramientas; decide *cuándo* pedir una herramienta y con qué argumentos JSON. | No abre conexiones HTTP, no ejecuta código, no ve tokens ni credenciales del servidor. |
| **MCP Host** | La aplicación del usuario (ej. app móvil, Claude Desktop, IDE). Controla el bucle del agente, pide confirmación al usuario y combina múltiples servidores. | No implementa la lógica interna de cada backend (Jira, Obsidian, SQL…). |
| **MCP Client** | Librería/conector dentro del Host (1 cliente por cada servidor). Habla **JSON-RPC 2.0** por `stdio` o `Streamable HTTP`. | No razona; solo serializa, envía, recibe y valida mensajes del protocolo. |
| **MCP Server** | Proceso local o servicio HTTP remoto que envuelve un sistema (archivos, BD, API). Expone primitivas y aplica control de acceso. | No ve toda la conversación del usuario ni puede ver otros servidores MCP conectados al mismo Host. |

---

## 2. El lenguaje común: JSON-RPC 2.0

Independientemente de si el transporte es local (`stdio`) o remoto (`Streamable HTTP`), **todos los mensajes MCP son JSON-RPC 2.0 en UTF-8**. Existen exactamente **3 tipos de mensaje**:

### 2.1 Request (Petición — espera respuesta)
Siempre lleva `jsonrpc: "2.0"`, un `id` único (número o string) y un `method`:
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "list_tasks",
    "arguments": { "view": "Not completed" }
  }
}
```

### 2.2 Response (Respuesta — correlacionada por `id`)
Devuelve el mismo `id` y **o bien `result` o bien `error`** (nunca ambos):
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      { "type": "text", "text": "{\"count\": 5, \"tasks\": [...]}" }
    ],
    "isError": false
  }
}
```
Si falla a nivel de protocolo (método inexistente, JSON malformado, parámetros inválidos):
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "error": {
    "code": -32602,
    "message": "Invalid params: unknown tool 'foo'"
  }
}
```

### 2.3 Notification (Notificación — unidireccional, **sin `id`**)
No espera respuesta del receptor (se usa para avisos de ciclo de vida, progreso o cambios de catálogo):
```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

---

## 3. Flujo completo de comunicaciones paso a paso

Este es el intercambio real completo desde que el usuario configura el servidor hasta que obtiene una respuesta del agente:

```mermaid
sequenceDiagram
    actor User as Usuario
    participant Host as Host + Cliente MCP
    participant LLM as LLM
    participant Srv as Servidor MCP (HTTP)

    Note over Host,Srv: Fase 0 — Autenticación (solo remoto HTTP)
    Host->>Srv: POST /mcp (sin token)
    Srv-->>Host: 401 Unauthorized + WWW-Authenticate: Bearer
    Note right of Host: Obtiene Bearer Token<br/>(token estático u OAuth 2.1)

    Note over Host,Srv: Fase 1 — Handshake / Descubrimiento de capacidades
    Host->>Srv: POST /mcp (initialize)
    Srv-->>Host: 200 OK (protocolVersion, capabilities, serverInfo, instructions)
    Host->>Srv: POST /mcp (notifications/initialized)
    Srv-->>Host: 202 Accepted

    Note over Host,Srv: Fase 2 — Descubrimiento de primitivas
    Host->>Srv: POST /mcp (tools/list)
    Srv-->>Host: 200 OK (lista de tools + JSON Schema + annotations)

    Note over User,Srv: Fase 3 — Turno real del usuario
    User->>Host: "¿Qué tareas de alta prioridad tengo abiertas?"
    Host->>LLM: Mensajes + definiciones de tools (inyectadas en contexto)
    LLM-->>Host: stop_reason: tool_use → list_tasks(view="Not completed", priority="High")
    Note right of Host: El Host valida permisos<br/>(si es escritura, pide confirmación)
    Host->>Srv: POST /mcp (tools/call: list_tasks)
    Srv-->>Host: 200 OK (result.content con las tareas)
    Host->>LLM: Añade tool_result y reanuda generación
    LLM-->>Host: Respuesta redactada para el usuario
    Host-->>User: Muestra la lista de tareas resumida
```

### Fase 0: Autenticación (en servidores remotos)
En `stdio` no hay autenticación de red (el proceso hereda el usuario del SO y variables de entorno). En **Streamable HTTP** hay dos mecanismos habituales:
1. **Bearer Token estático:** El cliente envía `Authorization: Bearer <token>` en **cada** petición `POST`. Si falta o es incorrecto, el servidor responde `401 Unauthorized` con `WWW-Authenticate: Bearer`.
2. **OAuth 2.1 (estándar MCP para apps SaaS/cloud):**
   - El cliente recibe `401` con un enlace a `/.well-known/oauth-protected-resource` (RFC 9728).
   - Descubre el Authorization Server (RFC 8414 / OIDC), realiza el flujo **OAuth 2.1 + PKCE** en el navegador del usuario y obtiene un Access Token cuyo `aud` (audiencia) es el propio servidor MCP.
   - Envía ese token en `Authorization: Bearer <access_token>` en las peticiones posteriores.

### Fase 1: Negociación inicial (Handshake clásico vs. Modo moderno stateless)

Existen dos "eras" del protocolo que conviene distinguir:

#### A) Ciclo clásico con `initialize` (spec `2025-03-26` / `2025-11-25`, mayoritario en clientes actuales)
1. **Cliente → Servidor (`initialize`):**
   ```json
   {
     "jsonrpc": "2.0",
     "id": 1,
     "method": "initialize",
     "params": {
       "protocolVersion": "2025-03-26",
       "capabilities": {},
       "clientInfo": { "name": "mobile-agent", "version": "1.0.0" }
     }
   }
   ```
2. **Servidor → Cliente (`InitializeResult`):**
   ```json
   {
     "jsonrpc": "2.0",
     "id": 1,
     "result": {
       "protocolVersion": "2025-03-26",
       "capabilities": {
         "tools": { "listChanged": false },
         "resources": { "listChanged": false },
         "prompts": { "listChanged": false }
       },
       "serverInfo": { "name": "obsidian-vault", "version": "1.0.0" },
       "instructions": "Read-only vault server scoped to /docs."
     }
   }
   ```
   - Si el servidor trabaja con sesiones con estado (*stateful*), puede devolver además la cabecera HTTP `Mcp-Session-Id: <uuid>`, que el cliente reenviará en todas las llamadas siguientes.
   - Si el servidor es **stateless** (recomendado para móvil/cloud y detrás de balanceadores), no necesita `Mcp-Session-Id` y cada `POST` es autosuficiente.
3. **Cliente → Servidor (`notifications/initialized`):** confirma que el cliente está listo; el servidor HTTP responde `202 Accepted` (sin cuerpo).

#### B) Ciclo moderno sin estado (spec `2026-07-28`)
- Elimina el handshake obligatorio y el `Mcp-Session-Id`.
- Cada petición lleva `io.modelcontextprotocol/protocolVersion` y `io.modelcontextprotocol/clientCapabilities` dentro de `params._meta`, junto con cabeceras HTTP `MCP-Protocol-Version`, `Mcp-Method` y (si aplica) `Mcp-Name`.
- El cliente puede llamar opcionalmente a `server/discover` antes de operar para consultar versiones y capacidades soportadas.

### Fase 2: Descubrimiento de herramientas (`tools/list`)
El cliente pregunta qué puede hacer el servidor:
```json
{ "jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {} }
```
El servidor devuelve el catálogo completo con su **JSON Schema** de entrada y sus **annotations** (pistas de seguridad para el Host):
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "list_tasks",
        "description": "List tasks matching Tasks.base (notes with type and status).",
        "inputSchema": {
          "type": "object",
          "properties": {
            "view": { "type": "string", "default": "Not completed" },
            "priority": { "type": "string" }
          }
        },
        "annotations": {
          "title": "List Tasks",
          "readOnlyHint": true,
          "destructiveHint": false,
          "idempotentHint": true,
          "openWorldHint": false
        }
      }
    ]
  }
}
```
> [!tip] Por qué importan las `annotations`
> - `readOnlyHint: true`: indica al Host que la herramienta no modifica estado (puede ejecutarse automáticamente sin interrumpir al usuario).
> - `destructiveHint: true`: avisa de posibles borrados/sobrescrituras para que el Host exija aprobación explícita.
> - `idempotentHint: true`: permite reintentar de forma segura ante cortes de red.
> - Aun así, son **pistas declaradas por el servidor**: la seguridad real siempre se impone en el servidor (p. ej., no exponiendo ninguna tool de escritura si se quiere solo lectura).

### Fase 3: Invocación (`tools/call`) y los dos canales de error
Cuando el LLM decide usar una tool, el Cliente MCP envía `tools/call`. Hay **dos formas distintas** de reportar un error:

1. **Error de protocolo JSON-RPC (`error: { code, message }`)**
   - Ejemplo: tool inexistente, JSON inválido, fallo interno no controlado.
   - Lo gestiona el Cliente MCP como fallo técnico de transporte/protocolo.
2. **Error de ejecución de herramienta (`result: { isError: true, content: [...] }`)**
   - Ejemplo: *"Nota no encontrada: /docs/Foo.md"* o *"El parámetro `view` debe ser 'Not completed', 'Completed' o 'All'"*.
   - **Se devuelve al LLM como observación normal**, lo que permite que el modelo entienda qué falló, corrija los argumentos y reintente automáticamente.

### Fase 4: Respuesta directa vs. Streaming (SSE)
En **Streamable HTTP**, el cliente siempre anuncia:
```http
Accept: application/json, text/event-stream
Content-Type: application/json
```
Esto permite al servidor elegir dinámicamente cómo responder a cada `POST`:
- **Operación rápida:** responde `200 OK` con `Content-Type: application/json` y el objeto JSON-RPC completo.
- **Operación larga:** responde `200 OK` con `Content-Type: text/event-stream` (Server-Sent Events), enviando eventos `notifications/progress` intermedios y, al final, el evento con la respuesta JSON-RPC final.

---

## 4. Transportes al detalle: `stdio` vs. `Streamable HTTP`

| Aspecto | `stdio` (local) | `Streamable HTTP` (remoto) |
|---|---|---|
| **Canal físico** | Tuberías del SO (`stdin` → servidor, `stdout` → cliente) | HTTP/HTTPS (`POST /mcp`) |
| **Delimitación** | 1 mensaje JSON-RPC por línea (`\n`) | 1 petición HTTP = 1 JSON-RPC (respuesta JSON o stream SSE) |
| **Logs del servidor** | **Solo por `stderr`** (escribir logs a `stdout` rompe el parser JSON-RPC) | Logs normales a archivo / `journald` / `stderr` |
| **Autenticación** | Variables de entorno + permisos del usuario local | `Authorization: Bearer` (token estático u OAuth 2.1) + TLS |
| **Sesiones / Escalado** | 1 subproceso por cliente | Soporta modo **stateless** (ideal para apps móviles, cloud y balanceadores) |
| **Detalles críticos detrás de proxy** | No aplica | Desactivar buffering en proxy (ej. `flush_interval -1` en Caddy) y configurar `allowed_hosts` (protección contra DNS rebinding) |

### Cabeceras HTTP habituales en Streamable HTTP
```http
POST /mcp HTTP/1.1
Host: example.com
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2025-03-26
Mcp-Session-Id: <opcional-solo-si-stateful>
```

---

## 5. Las 3 primitivas del servidor y quién las controla

| Primitiva | Métodos JSON-RPC | Quién decide usarla | Ejemplo |
|---|---|---|---|
| **Tools** | `tools/list`, `tools/call` | **El modelo (LLM)** (bajo política del Host) | `list_tasks`, `search_notes`, `read_note` |
| **Resources** | `resources/list`, `resources/templates/list`, `resources/read` | **La aplicación Host** (o el usuario al adjuntar contexto) | `file:///docs/schema.sql`, `vault://Tasks.base` |
| **Prompts** | `prompts/list`, `prompts/get` | **El usuario** (p. ej. comandos `/slash`) | `/resumen-semanal`, `/triage-incidencia` |

---

## 6. Comunicación Servidor → Cliente (notificaciones e interacciones)

Aunque casi todo el tráfico lo inicia el cliente, el servidor también puede comunicarse hacia el cliente:
- **Notificaciones de progreso (`notifications/progress`):** dentro de una respuesta SSE para informar del avance de una tarea larga.
- **Cambios de catálogo (`notifications/tools/list_changed`, `notifications/resources/list_changed`):** avisan al cliente de que vuelva a llamar a `tools/list` porque han cambiado las herramientas disponibles.
- **Suscripciones (`subscriptions/listen` en `2026-07-28`):** escucha de cambios en recursos.
- **Petición de datos al usuario (Elicitation / MRTR):** cuando una herramienta necesita confirmación o un dato extra del usuario antes de terminar; en la spec moderna se devuelve `resultType: "input_required"` con `inputRequests` y el cliente reintenta la llamada aportando `inputResponses`.

---

## 7. Resumen rápido de métodos JSON-RPC (Cheat Sheet)

| Dirección | Método                              | Tipo         | Propósito                                         |
| --------- | ----------------------------------- | ------------ | ------------------------------------------------- |
| C → S     | `initialize`                        | Request      | Handshake inicial clásico (versión + capacidades) |
| C → S     | `notifications/initialized`         | Notification | Confirma fin del handshake clásico                |
| C → S     | `server/discover`                   | Request      | Descubrimiento stateless (`2026-07-28`)           |
| C → S     | `ping`                              | Request      | Comprobar que el otro extremo sigue vivo          |
| C → S     | `tools/list`                        | Request      | Obtener catálogo de herramientas y JSON Schemas   |
| C → S     | `tools/call`                        | Request      | Ejecutar una herramienta con argumentos JSON      |
| C → S     | `resources/list` / `resources/read` | Request      | Listar o leer datos por URI                       |
| C → S     | `prompts/list` / `prompts/get`      | Request      | Listar o expandir plantillas de prompt            |
| S → C     | `notifications/progress`            | Notification | Reportar progreso durante una llamada SSE         |
| S → C     | `notifications/tools/list_changed`  | Notification | Indicar que el catálogo de tools ha cambiado      |

---

Relacionado: [[AI/Agents/MCP|MCP — Model Context Protocol (referencia general)]] · [[AI/Agents/Agents|AI Agents & Workflows]] · [[AI/Agents/Code Mode vs MCP|Code Mode vs MCP]]
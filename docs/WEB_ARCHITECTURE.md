# ZenGUI — Planned Self-Hosted Web Editor Architecture

> **Status:** Architectural Design Document (Phase 0). Neither the web frontend nor the HTTP backend is implemented yet.

---

## 1. Design Objectives

The ZenGUI web editor is designed to be **completely self-hosted alongside the Minecraft server** with zero dependency on any centralized Zen Studios cloud service.

Key principles:
1. **Strict Separation of Concerns:** The web frontend is a standalone static SPA (Single Page Application) communicating exclusively through a versioned JSON HTTP API (`/api/v1/...`). Minecraft-specific logic stays inside the Java plugin core.
2. **Secure by Default:** Never expose an unauthenticated administrative interface. Bind to `127.0.0.1` (loopback) by default and require explicit opt-in and TLS termination via a reverse proxy for remote access.
3. **Zero Main-Thread Blocking:** All HTTP I/O, JSON parsing, authentication, and schema validation run on dedicated non-blocking HTTP worker threads. Only validated state publication or live preview dispatch crosses into Paper/Folia schedulers via `ZenLib`'s `ZenScheduler`.

---

## 2. High-Level Component Boundaries

```
+------------------------------------+
|   Browser (Drag-and-Drop Editor)   |  Static assets served locally (no external CDN required)
+-----------------+------------------+
                  | HTTPS (via reverse proxy) or localhost HTTP
                  v
+------------------------------------+
|   ZenGUI Embedded HTTP Gateway     |  Dedicated non-blocking worker pool (never blocks server threads)
|   - AuthN/AuthZ middleware         |  Short-lived session tokens issued via in-game/console pairing
|   - Rate limiting & CSRF/CORS      |  Strict origin validation, payload size caps
|   - Versioned REST API (/api/v1)   |  JSON schema validation + dry-run compiler
+-----------------+------------------+
                  | Validated immutable commands/DTOs
                  v
+------------------------------------+
|   ZenGUI Core Domain & Revisions   |  Platform-independent GUI schema, revision store, action validator
+-----------------+------------------+
                  | ZenScheduler (Entity / Global / Async)
                  v
+------------------------------------+
|   Paper / Purpur / Folia Adapter   |  Inventory rendering, click dispatch, Nexo/ItemsAdder/PAPI bridges
+------------------------------------+
```

---

## 3. Versioned API Contract (Proposed Design)

All endpoints live under `/api/v1/` with explicit schema versioning in payloads (`schemaVersion: 1`) so future editor upgrades remain backward compatible:

| Method & Path (Proposed) | Responsibility | Required Permission |
|---|---|---|
| `POST /api/v1/auth/exchange` | Exchanges a one-time, short-lived in-game/console pairing token for an authenticated session | In-game/console admin grant |
| `GET /api/v1/capabilities` | Returns supported materials, sound keys, optional integrations (Nexo/ItemsAdder/PAPI), and schema version | `zengui.web.view` |
| `GET /api/v1/menus` | Lists managed GUIs and active revision metadata | `zengui.web.view` |
| `GET /api/v1/menus/{id}` | Fetches a GUI definition and revision history | `zengui.web.view` |
| `PUT /api/v1/menus/{id}` | Validates and saves a new immutable revision (optimistic concurrency via `baseRevision`) | `zengui.web.edit` |
| `POST /api/v1/menus/{id}/preview` | Dispatches a live in-game preview to the authenticated administrator's online player entity | `zengui.web.preview` |
| `POST /api/v1/menus/{id}/rollback` | Restores an earlier revision | `zengui.web.edit` |

---

## 4. Security & Authorization Model

1. **Authentication:**
   - **No default passwords, no anonymous admin access.**
   - Administrators generate a single-use, cryptographically random, short-lived (e.g., 2–5 minute TTL) pairing token in-game or from the server console.
   - Exchanging the token establishes an `HttpOnly`, `SameSite=Strict` session cookie (with `Secure` enabled behind HTTPS) or scoped bearer token bound to the issuing identity and permission set.
2. **Authorization & Command Execution Safeguards:**
   - Editing click actions that execute console or elevated commands (`console_command`, `op_command`) must be gated behind a dedicated high-privilege permission (e.g., `zengui.web.privileged-actions`) and disabled by default unless explicitly permitted in server configuration.
   - All incoming payloads undergo strict schema validation (slot bounds, inventory size, string length caps, MiniMessage/material validation, allowed action allowlists) before touching plugin state.
3. **Network Binding & Remote Access:**
   - The embedded HTTP listener binds exclusively to `127.0.0.1` by default (e.g., `127.0.0.1:8765`), and the web server module itself starts disabled until explicitly enabled by an administrator.
   - For remote administration, administrators should terminate TLS via an external reverse proxy (such as Caddy, Nginx, or Traefik) forwarding to `127.0.0.1`, rather than exposing plaintext HTTP to the public internet.
   - Audit every authentication attempt, GUI edit, rollback, and privileged action save (integrating cleanly with `ZenSecurity` when present).

---

## 5. Threading & Folia Safety Contract

- **HTTP Threads:** Handle TLS/proxy headers, authentication, rate limiting, JSON deserialization, schema validation, and revision persistence (via async storage).
- **No Direct World/Entity Access on HTTP Threads:** HTTP handlers never call Bukkit/Paper player, world, or inventory methods directly.
- **Bridge to Minecraft Threads:**
  - Publishing a new immutable GUI revision swaps an atomic snapshot in memory (lock-free readers).
  - Triggering a live preview for an online administrator schedules inventory opening onto that player's **entity scheduler** via `ZenLib`'s `ZenScheduler.runEntity(...)`.
  - Querying available registries/integrations reads immutable cached metadata populated during plugin startup/reload.

---

## 6. Future Implementation Packaging

To avoid bloating the core plugin JAR or coupling Java releases to Node/frontend toolchains:
- Maintain the web UI source in a dedicated subdirectory (e.g., `web/`) or companion module that builds static assets cleanly.
- Embed only minimal, audited HTTP server dependencies (relocated if shaded) or use JDK's built-in `com.sun.net.httpserver` / a lightweight non-blocking library evaluated during Phase 4.

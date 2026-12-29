# ZenGUI

[![Build](https://github.com/zenstudios-dev/ZenGUI/actions/workflows/build.yml/badge.svg)](https://github.com/zenstudios-dev/ZenGUI/actions/workflows/build.yml) [![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE) [![Java](https://img.shields.io/badge/Java-21%2B-orange.svg)](https://adoptium.net/)

An extensible Minecraft inventory GUI creation and management platform featuring planned in-game and self-hosted web-based editors for **Paper, Purpur, and Folia** servers.

> **Status:** Phase 0 — Project Foundation (`0.1.0-SNAPSHOT`). Only the Gradle project scaffold, `ZenLib` runtime verification, and plugin lifecycle shell are implemented. Both the in-game GUI runtime/builder and the self-hosted web editor are planned.

---

## Project Overview

ZenGUI provides a declarative, versioned system for creating, previewing, managing, and opening custom Minecraft inventory menus. Administrators will be able to build GUIs either interactively in-game or visually through a self-hosted browser editor bundled alongside the server, while developers can programmatically register and open GUIs via a public API.

See [docs/WEB_ARCHITECTURE.md](docs/WEB_ARCHITECTURE.md) for the planned self-hosted web editor architecture, API boundaries, security model, and reverse proxy deployment guidelines.

---

## Feature Overview: Implemented vs. Planned

### Implemented (Phase 0 Foundation)

- Gradle 9.9.4 Kotlin DSL project targeting Java 21 bytecode and Paper 1.21 API (`paper-plugin.yml`).
- Required runtime dependency declaration on `ZenLib` (`load: BEFORE`, `required: true`, `join-classpath: true`) with startup API compatibility verification (`ZenGUIPlugin`).
- JUnit 5 test harness, Spotless formatting, `-Xlint:all -Werror`, and GitHub Actions CI workflow.
- Self-hosted web editor architectural blueprint ([docs/WEB_ARCHITECTURE.md](docs/WEB_ARCHITECTURE.md)).

### Planned Functionality (Not Yet Implemented)

- **GUI Definition & Runtime:** Configurable inventory layouts and sizes, Adventure/MiniMessage titles, custom item names, lore, materials, quantities, enchantments, conditional item visibility, permission-based access, multi-action click pipelines, menu-to-menu navigation, sounds, and live previews.
- **Authoring & Governance:** Interactive in-game GUI builder, visual drag-and-drop self-hosted web editor, reusable templates, configuration import/export, and GUI version/revision management.
- **Developer API:** Public API (`com.zenstudios.zengui.api`) for registering dynamic GUI providers, custom action types, and opening menus safely across regions.

---

## Compatibility

### Minecraft & Server Platform Compatibility Matrix

ZenGUI targets **Minecraft 1.21 through 26.4.1** on **Paper, Purpur, and Folia** (wherever published server builds exist). Spigot and CraftBukkit are unsupported.

| Minecraft Version | Required Server Java | Paper | Purpur | Folia | Testing Status |
|---|---|---|---|---|---|
| 1.21 – 26.3 | Java 21 (1.21.x) / Java 25 (26.x) | Intended | Intended | Intended (where Folia builds exist) | Unverified on live servers |
| 26.4 | Java 25 | Experimental (alpha) | Experimental | Unavailable | Unverified on live servers |
| 26.4.1 (Primary Target) | Java 25 | Experimental (`26.4.1.build.93-beta`) | Experimental | Unavailable (latest Folia is `26.3`) | Unverified on live servers |

- `folia-supported: true` is **intentionally omitted** from `paper-plugin.yml` until entity-scheduled inventory handling and non-blocking web bridge execution are implemented and verified on live Folia servers.
- Single-JAR builds emit Java 21 bytecode (`--release 21`) compiled against `paper-api:1.21-R0.1-SNAPSHOT`.

### Java Requirements

- **Runtime:** Java 21 (Minecraft 1.21.x) or Java 25 (Minecraft 26.x)
- **Build Toolchain:** JDK 21 (default) or JDK 25 (`-PbuildJava=25`)

---

## Dependencies & Optional Integrations

- **Required Runtime Dependency:** **ZenLib** (`>= 0.1.0`, installed separately in `plugins/`).
- **Planned Optional Integrations (Not Yet Implemented):**
  - **Nexo** and **ItemsAdder** (custom items, textures, and icons in GUI slots)
  - **PlaceholderAPI** (dynamic item names, lore, and visibility conditions)
  - **LuckPerms** / permission checks (slot visibility and action authorization)
  - Economy providers via ZenLib (paid menu actions)

---

## Installation

> No releases have been published yet. To run the Phase 0 foundation snapshot:

1. Build `ZenLib` and `ZenGUI` from source.
2. Place both `ZenLib-0.1.0-SNAPSHOT.jar` and `ZenGUI-0.1.0-SNAPSHOT.jar` in your server's `plugins/` folder.
3. Start the server; ZenGUI will verify `ZenLib` availability and log startup.

---

## Configuration

No configuration files are generated in Phase 0. Future phases will store versioned GUI schemas, template libraries, revision metadata, and local-only web server bindings (disabled or bound to `127.0.0.1` by default with mandatory authentication).

---

## Commands and Permissions

No commands or permissions are implemented in Phase 0.

---

## Building from Source & Development Setup

ZenGUI resolves `ZenLib` automatically via a Gradle composite build when `ZenLib` is located at `../ZenLib`:

```bash
./gradlew clean check build --no-daemon
./gradlew clean check build --no-daemon -PbuildJava=25
```

Override the ZenLib path with `-PzenLibDir=/path/to/ZenLib`, or run `./gradlew publishToMavenLocal` in `ZenLib`.

Output artifact: `build/libs/ZenGUI-0.1.0-SNAPSHOT.jar`.

---

## Developer API

A public developer API (`com.zenstudios.zengui.api`) for registering GUIs, custom click actions, and condition evaluators is **planned** for future phases. None is published in Phase 0.

---

## Development Roadmap

- **Phase 0 — Project Foundation & Architecture (Current):** Gradle Kotlin DSL scaffold, `ZenLib` dependency wiring, unit tests, CI workflow, documentation, and self-hosted web editor architecture blueprint.
- **Phase 1 — Declarative GUI Schema & Runtime Engine:** Schema-versioned GUI model, item/action/condition engine, inventory session management on entity schedulers, and pure-Java validation tests.
- **Phase 2 — In-Game Editor, Templates & Revisions:** Interactive in-game GUI builder, templates, import/export, and revision history/rollback.
- **Phase 3 — External Integrations & Developer API:** Optional Nexo, ItemsAdder, and PlaceholderAPI adapters plus public `com.zenstudios.zengui.api`.
- **Phase 4 — Self-Hosted Web Editor & Versioned HTTP API:** Embedded non-blocking local HTTP server (localhost-bound by default), secure authentication & RBAC, strict schema validation, and decoupled drag-and-drop SPA frontend.
- **Phase 5 — Security Audit, Multi-Version & Folia Verification:** Security hardening of web endpoints, live Paper/Purpur/Folia verification across 1.21–26.4.1, and `1.0.0` release preparation.

---

## Known Limitations

- Phase 0 contains only the plugin foundation and `ZenLib` verification; neither the GUI runtime nor the web editor is implemented yet.
- Not yet tested on live Paper, Purpur, or Folia servers.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and pull request guidelines.

---

## License

ZenGUI is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE).

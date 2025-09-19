## SchemFlow Wiki

Get started with the links below:

- [Installation](Installation)
- [Configuration](Configuration)
- [Commands](Commands)
- [Skript API](Skript-API)
- [World Provisioning](World-Provisioning)
- [Build & Release](Build-and-Release)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
 - [Migration](Migration)

SchemFlow is a Paper/Purpur plugin for high-performance schematic workflows using S3/MinIO storage.
It supports WorldEdit or FAWE (you only need one) and optional Skript integration.

---

### Quick Start

1. Download the latest jar from Releases
2. Drop `SchemFlow-<version>-all.jar` into `plugins/`
3. Install WorldEdit OR FAWE (Skript optional)
4. Start once to generate `plugins/SchemFlow/config.yml`
5. Configure S3/MinIO settings (`endpoint`, `accessKey`, `secretKey`, `bucket`)

Useful commands:
- `/SchemFlow help` — overview
- `/SchemFlow list` — list available schematics (grouped)
- `/SchemFlow upload <id> [-e] [-a] [-b]` — export + upload
- `/SchemFlow paste [group:]name [-e] [-a] [-b]` — paste at player
- `/SchemFlow fetch [group:]name [destDir]` — download to disk
- `/SchemFlow restore <name> [-group <dest>]` — restore from trash
- `/SchemFlow trash clear --confirm` — permanently clear trash
- `/SchemFlow undo` / `/SchemFlow redo` — delete undo/redo or delegate to WorldEdit history

Ephemeral cache: Paste uses `plugins/SchemFlow/work/cache/` (purged on enable/reload/disable). Use `/SchemFlow fetch` for a persistent file.

### Requirements
- Minecraft 1.21+
- Java 21+
- Paper or Purpur
- WorldEdit 7.2.18+ OR FAWE (you do not need both)

### Links
- Project: https://github.com/c4g7-dev/SchemFlow
- Releases: https://github.com/c4g7-dev/SchemFlow/releases
- Issues: https://github.com/c4g7-dev/SchemFlow/issues

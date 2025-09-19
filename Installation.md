# Installation

## Requirements
- Minecraft 1.21+
- Java 21+
- Paper or Purpur server
- WorldEdit 7.2.18+ OR FastAsyncWorldEdit (FAWE) — you do not need both
- Optional: Skript 2.7+

## Steps
1. Download the latest `SchemFlow-<version>-all.jar` from Releases.
2. Place the jar into your server `plugins/` folder.
3. Install WorldEdit or FAWE (and Skript if you want Skript features).
4. Start the server once to generate config files.
5. Configure S3/MinIO credentials in `plugins/SchemFlow/config.yml` (set `endpoint`, `accessKey`, `secretKey`, `bucket`, and optionally `extension: schem` or `schematic`).
6. Restart or use `/SchemFlow reload` after saving.

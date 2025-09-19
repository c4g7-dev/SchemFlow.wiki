# FAQ

**Do I need both WorldEdit and FAWE?**
No. Install one. FAWE is a drop-in replacement for WorldEdit.

**Where are schematics stored?**
In your S3/MinIO bucket under the configured root directory (`storage.rootDir`), grouped by folder prefix, using the configured extension (`.schem` or `.schematic`).

**What happened to .schm bundles?**
They were removed in 0.5.11 in favor of direct native WorldEdit schematic storage. This reduces complexity and avoids an extra extraction step.

**How do I migrate old .schm bundles?**
Manually extract the contained `.schem` file locally (using a zip tool if they were zip-like) and re-upload with `/SchemFlow upload <id> [-group <g>]`.

**How do I opt out of bStats?**
Edit `plugins/bStats/config.yml` and set `enabled: false`.

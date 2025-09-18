# Configuration

File: `plugins/SchemFlow/config.yml`

Keys:
- `endpoint`: S3 endpoint host:port or URL
- `secure`: true/false for HTTPS
- `accessKey` / `secretKey`: credentials
- `bucket`: bucket name
- `extension`: default `schm`
- `downloadDir`: local target for downloads
- `storage.rootDir`: S3 prefix root (default `FlowStack/SchemFlow`)
- `storage.defaultGroup`: default group name (default `default`)
- `autoListOnStart`: log a single summary line
- `fetchOnStart`: optional schematic to fetch
- `cacheRefreshSeconds`: periodic cache refresh (0=off)
- `provisionOnStartup`: enable provisioning system

Storage Hierarchy:
- `storage.rootDir`: root folder prefix within S3 bucket (default `FlowStack/SchemFlow`)
- `storage.defaultGroup`: name used when group is not specified (default `default`)

Notes:
- `list` shows schematics grouped by group.
- `paste`/`fetch`/`delete` accept `group:name` syntax (e.g., `nature:mountain1`).
- `upload` continues to use `-group <name>`.

See World Provisioning for the `worlds:` section schema.

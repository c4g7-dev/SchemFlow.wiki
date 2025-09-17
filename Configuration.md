# Configuration

File: `plugins/Skyd.Flow/config.yml`

Keys:
- `endpoint`: S3 endpoint host:port or URL
- `secure`: true/false for HTTPS
- `accessKey` / `secretKey`: credentials
- `bucket`: bucket name
- `extension`: default `schm`
- `downloadDir`: local target for downloads
- `autoListOnStart`: log a single summary line
- `fetchOnStart`: optional schematic to fetch
- `cacheRefreshSeconds`: periodic cache refresh (0=off)
- `provisionOnStartup`: enable provisioning system

See World Provisioning for the `worlds:` section schema.

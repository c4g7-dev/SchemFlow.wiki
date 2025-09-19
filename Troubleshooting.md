# Troubleshooting

## Plugin doesn’t enable
- Ensure WorldEdit or FastAsyncWorldEdit is installed
- Check console for S3/MinIO credential errors

## bStats shows 0/0
- Keep server online 10–15 minutes
- Check `plugins/bStats/config.yml` is enabled
- Enable debug logging; look for 200 OK
- 429 means rate limited temporarily

## Paste/upload fails
- Verify bucket and permissions
- Ensure the schematic file ends with the configured extension (`.schem` / `.schematic`)
- Confirm object exists at expected key: `<rootDir>/SF_<group>/<name>.<ext>`
- Check console for WorldEdit format detection errors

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
- Check `.schm` bundle contains a `.schem`

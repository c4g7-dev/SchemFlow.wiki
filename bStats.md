# bStats

- Plugin ID: 27301
- Anonymous usage metrics only
- Opt-out: Edit `plugins/bStats/config.yml` and set `enabled: false`
- Debug: Set `logFailedRequests`, `logSentData`, and `logResponseStatusText` to `true` and restart
- Dashboard updates can lag 5–15 minutes
- 429 responses mean rate limiting; SchemFlow will retry later

# World Provisioning

Enable with `provisionOnStartup: true` and define `worlds:` entries.

Example:
```yaml
worlds:
  - name: "lobby"
    enabled: true
    flat: true
    schem: "lobby_base"
    pasteAt: "0,64,0"
    gamerules:
      doMobSpawning: false
      doDaylightCycle: false
      doWeatherCycle: false
      randomTickSpeed: 0
```

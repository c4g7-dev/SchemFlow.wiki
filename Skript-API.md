# Skript API

Expressions:
- `schemflow schematics` — list schematic names (default group) and `group:name` for others

Effects:
- `fetch schemflow schematic "%string%" [to %-string%]` — accepts `group:name`
- `paste schemflow schematic "%string%" at %location%` — accepts `group:name`

Examples:
```vb
set {_list::*} to schemflow schematics
fetch schemflow schematic "lobby:castle" to "plugins/FlowStack/schematics"
paste schemflow schematic "lobby:castle" at location of player
```

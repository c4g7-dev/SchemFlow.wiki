# Skript API

Expressions:
- `schemflow schematics` — list schematic names

Effects:
- `fetch schemflow schematic "%string%" [to %-string%]`
- `paste schemflow schematic "%string%" at %location%`

Examples:
```vb
set {_list::*} to schemflow schematics
fetch schemflow schematic "lobby" to "plugins/FlowStack/schematics"
paste schemflow schematic "lobby" at location of player
```

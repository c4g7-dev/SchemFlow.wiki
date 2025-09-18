# Commands

- `/SchemFlow help`
- `/SchemFlow list`
- `/SchemFlow fetch <name> [destDir] [-group <name>]`
- `/SchemFlow pos1`
- `/SchemFlow pos2`
- `/SchemFlow upload <id> [-e] [-a] [-b] [-group <name>]`
- `/SchemFlow paste <name> [-e] [-a] [-b] [-group <name>]`
- `/SchemFlow delete <name>`
- `/SchemFlow cache`
- `/SchemFlow reload`
- `/SchemFlow provision <world>`
- `/SchemFlow groups`
- `/SchemFlow group create <name>`

Flags:
- `-e`: entities
- `-a`: ignore air
- `-b`: biomes
- `-group <name>`: use a named group for storage

## Permissions

- `schemflow.admin` — Full access (op default)
- `schemflow.help` — View help (true)
- `schemflow.list` — List schematics (true)
- `schemflow.fetch` — Download schematic (true)
- `schemflow.pos1` — Set pos1 (true)
- `schemflow.pos2` — Set pos2 (true)
- `schemflow.upload` — Upload schematic (op)
- `schemflow.paste` — Paste schematic (op)
- `schemflow.delete` — Delete schematic (op)
- `schemflow.cache` — Refresh cache (op)
- `schemflow.reload` — Reload config (op)
- `schemflow.provision` — Provision world (op)
- `schemflow.groups` — List groups (op)
- `schemflow.group.create` — Create group (op)

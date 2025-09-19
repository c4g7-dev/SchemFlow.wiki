# Commands & Permissions

- `/SchemFlow help`
- `/SchemFlow list`
- `/SchemFlow fetch [group:]name [destDir]` or `/SchemFlow fetch /path/to/name(.schm) [destDir]`
- `/SchemFlow pos1`
- `/SchemFlow pos2`
- `/SchemFlow upload <id> [-e] [-a] [-b] [-group <name>]`
- `/SchemFlow paste [group:]name [-e] [-a] [-b]`
- `/SchemFlow delete [group:]name`
- `/SchemFlow restore name [-group dest]`
- `/SchemFlow trash` — list trashed schematics
- `/SchemFlow trash clear --confirm` — permanently clear trash
- `/SchemFlow undo`
- `/SchemFlow redo`
- `/SchemFlow cache`
- `/SchemFlow reload`
- `/SchemFlow provision <world>`
- `/SchemFlow groups`
- `/SchemFlow group create <name>`
 - `/SchemFlow group delete <name> [--confirm]`
 - `/SchemFlow group rename <old> <new>`

## Undo / Redo Notes
`/SchemFlow undo` and `/SchemFlow redo` revert SchemFlow delete actions first. If no delete action is pending they delegate to WorldEdit (`//undo` / `//redo`) for pasted changes.

## Ephemeral Cache
Pastes use an ephemeral cache under `plugins/SchemFlow/work/cache/` which is cleared on enable, reload, and disable. Use `/SchemFlow fetch` to persist a schematic locally.

Flags:
- `-e`: entities
- `-a`: ignore air
- `-b`: biomes
- `-group <name>`: use a named group for storage (upload only)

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
- `schemflow.restore` — Restore schematic from trash (op)
- `schemflow.trash.clear` — Permanently clear trash (op)
- `schemflow.cache` — Refresh cache (op)
- `schemflow.reload` — Reload config (op)
- `schemflow.provision` — Provision world (op)
- `schemflow.groups` — List groups (op)
- `schemflow.group.create` — Create group (op)
 - `schemflow.group.delete` — Delete group (op)
 - `schemflow.group.rename` — Rename group (op)

## Confirmation Behaviors

- `group delete` without `--confirm` shows how many schematics are inside the group before requiring confirmation.
- `trash clear` without `--confirm` shows how many trashed schematics will be permanently deleted.

## Case-Sensitive Group Renames

Renaming a group to a different casing (e.g., `nature` -> `Nature`) is allowed; only exact matches are rejected.

# Migration: Bundles (.schm) to Native Schematics

Version 0.5.11 removed legacy `.schm` bundle handling. SchemFlow now stores raw WorldEdit schematic files only (`.schem` or `.schematic`). This simplifies uploads, avoids temporary extraction, and improves paste performance.

## What Changed
- Previous versions optionally packed a `.schem` inside a `.schm` wrapper.
- 0.5.11+ uploads and fetches only the native schematic file.
- Trash, restore, group operations, and tab completion all work directly with native names.

## How to Migrate Existing Bundles
1. Locate old `.schm` objects in your bucket (paths like `FlowStack/SchemFlow/SF_<group>/<name>.schm`).
2. Download them locally.
3. Extract the contained `.schem` file (if not already plain). If the file is not a standard archive, rename to `.zip` and try extracting—old test bundles were simple archives.
4. Upload the extracted schematic back:
   ```
   /SchemFlow upload <name> [-group <group>]  (using the selection you want) 
   ```
   or place the `.schem` into your selection workflow and re-capture if original region is available.
5. (Optional) Delete the old `.schm` objects from the bucket to save space.

## Verification
- Run `/SchemFlow list` to confirm the schematic appears.
- Test `/SchemFlow paste <group>:<name>`.
- Use `/SchemFlow undo` to revert if needed.

## FAQ
**Can I still configure a custom extension?**  
Yes, `extension` accepts `schem` or `schematic`. Other values are ignored/fallback to `schem`.

**Will `.schm` come back?**  
No current plans; native formats are simpler and widely supported.

**Do I need to migrate immediately?**  
Only if you still rely on `.schm` objects. They will no longer be listed or fetched by SchemFlow.

---
Need help? Open an issue or ask in Discord.

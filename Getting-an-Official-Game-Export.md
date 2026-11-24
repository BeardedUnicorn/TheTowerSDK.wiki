> _Generated from the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# Getting an Official Game Export


First tap your **Player ID five times** in The Tower to create your first export and reveal the export controls. Then open **Settings → Toggles → External Tools Export → Manual Export**. Enable **Auto Export for External Tools** to keep the export updated. Import only `tool_export.json`.

On Android and emulators the export is in `Android/data/com.TechTreeGames.TheTower/files/tool_export.json`. Copy it to a folder your browser can access, or use [adb-bridge](https://github.com/TmRxJD/adb-bridge) to pull the official export.

On a Mac the game writes it to `~/Library/Containers/<id>/Data/Documents/tool_export.json`, where `<id>` is a UUID that differs per install. `findToolExport()` from `@beardedunicorn/thetowersdk/node` scans for it, and the MCP save tools use it when no path is given. Set `TOWER_TOOL_EXPORT` to the file's path to name it outright on any platform.

Private saves such as `playerInfo.dat`, encrypted containers and legacy binary save files are unsupported. The SDK accepts no decryption keys and provides no decryption service.

**Attempting to bypass save-file encryption violates The Tower Terms of Service.**

```ts
import { decodeSaveFile } from '@beardedunicorn/thetowersdk/save-decoder'
const root = await decodeSaveFile(await exportFile.arrayBuffer())
```

Export files contain personal account data. Tell users plainly if your tool uploads them anywhere.

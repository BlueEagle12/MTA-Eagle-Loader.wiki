# Eagle Loader Debugging Guide

Eagle Loader 3.5 includes robust debugging tools to help you track down asset, map, or model problems—especially those that cause client crashes, missing assets, or broken streaming.

---

## Enabling Debug Mode

To start debugging, open your `config.lua` and set:

```lua
modelCrashDebug = true
streamDebug = true
```

* `modelCrashDebug`: Enables detailed model spawn tracking for crash investigation.
* `streamDebug`: Enables verbose logging for asset/model streaming.

After changing these, restart Eagle Loader and any dependent map resources.

---

## Debugging a Model Crash

If your game **crashes** when loading a map or area, follow these steps:

### 1. **Enable `modelCrashDebug`**

When modelCrashDebug is enabled, Eagle Loader will bypass standard .map loading and forcibly spawn every model included in the resource at coordinates 0,0,0. During this process, your player will be locked at that position to easily observe which model (and index) causes a crash. The system outputs each spawn attempt and result to chat, making it easy to identify problematic models.

### 2. **Attempt to Load the Problematic Map**

* Watch your debug console/logs.
* Eagle Loader will print something like:

  ```
  Trying to spawn object ID garage_door_1 at index 5/250
  Spawned object ID garage_door_1 at index 5/250
  Trying to spawn object ID factory_pillar at index 8/250
  Spawned object ID factory_pillar at index 8/250
  Trying to spawn object ID my_crash_model at index 52/250
  ```
* **The last (Trying to spawn) model printed before the crash is almost always the problematic ibe.**

### 3. **What to Do Next**

* **Check the DFF file:** Try importing it into Blender, 3DS Max, or another RenderWare tool to verify it’s not corrupt.
* **Check COL/TXD files:** Corrupt collision or texture files can also cause crashes. Make sure all referenced files are present and valid.
* **Review Map Definitions:** Ensure the problematic model’s entry in your map/definition is correct.

---

## Understanding Other Error Messages

Eagle Loader will print **clear errors** when it detects a problem. Here’s what they mean:

* `Error: <TYPE>: <NAME> could not be found!`

  * The file is missing or the filename is wrong. Double-check paths and spelling.
* `Error: <TYPE>: <NAME> could not be loaded!`

  * The file is corrupt or invalid for this asset type.
* `Error: Model ID <ID> not found in cache (Default).`

  * You’re referencing a model ID that wasn’t properly loaded, or isn’t in your definitions.
* `MALFORMED WATER - <line>`

  * Your water.dat contains an invalid line (should have 29 float values per line).

---

## Other Useful Debug Tools

* `/currentZone`: Prints your current Eagle Loader zone (if using the water loader and radar debugging).

* `/nearbybuildings` (Range - 300): Prints the IDs of the nearest buildings and their distances.
* `/nearbyobjects` (Range - 300): Prints the IDs of the nearest objects and their distances.

---


## Need More Help?

If you encounter a confusing error or crash, **copy the last few debug lines** and create an issue on GitHub with your models and map definitions attached. This helps others reproduce and diagnose your problem.

---

* WIP - /eagledebug - Enable / disable 3D debug markers with IDs and Zones.


**Eagle Loader** aims to make debugging as painless as possible. If something is unclear, open an issue and I'll improve the docs!

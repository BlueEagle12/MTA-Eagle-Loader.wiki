# Eagle Loader – Configuration Settings

This page documents the available runtime settings for the Eagle Loader 

These options control model loading, streaming behavior, draw distances, and fixes for alpha rendering issues.

---

## IMG File Loading

```lua
IMGNames = {'dff', 'col', 'txd', 'custom'}
maxIMG = 2
```

* **IMGNames**: What `.img names the loader for look for inside /imgs.
* **maxIMG**: The number of IMG files to scan for each type (`txd_1.img`, `txd_2.img`, etc.).

---

##  Streaming & Distances

```lua
streamEverything             = true
removeDefaultMap             = true
allocateDefaultIDs           = true
highDefLODs                  = false
streamingMemoryAllowcation   = 512
streamingBufferAllowcation   = 150
drawDistanceMultiplier       = 1.5
modelCrashDebug              = false
```

* **streamEverything**: If `true`, all defined objects are streamed automatically. Legacy setting, best to keep enabled.
* **removeDefaultMap**: If `true`, removes the default San Andreas map. Disable if you want to use along side the default map.
* **allocateDefaultIDs**: Allows the use of default GTA object IDs. Disable if you want to use along side default map.
* **highDefLODs**: If `true`, draws all LODs as the HOD counterparts at all times.
* **streamingMemoryAllowcation**: (MB) Adjust to control total texture/model memory pool.
* **streamingBufferAllowcation**: (MB) Controls preloaded model buffer to reduce pop-in.
* **drawDistanceMultiplier**: Scales all object draw distances.
* **modelCrashDebug**: Debug mode; spawns each model at 0,0,0 to help find models responsible for crashing.

---

##  LOD Attachments

```lua
lodAttach = {
    ["Tram"] = true
}
```

* **lodAttach**: Specifies parent objects to which LODs should be automatically attached.

  * Useful for mobile entities like the `Tram` in Liberty City.

---

##  Alpha Blending Fixes

```lua
alphaFixApply = {
    "*plant*", "*grass*", "*foliage*", "*flower*",
    "*leave*", "*fern*", "*palm*", "kbtree4_test", "FENCE8", "FENCE12"
}

enableAlphaFix = true
```

* **alphaFixApply**: List of texture name patterns to apply automatic alpha discard shaders to (to fix blue halos and bad transparency).
* **enableAlphaFix**: Master toggle for alpha shader fixes. Disable if using your own custom vegetation shaders.

---

##  Notes

* These settings are defined in `config.lua`.

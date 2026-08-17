# Configuration

Eagle Loader 4.02 reads runtime settings from `eagleLoader/config.xml`. The older `config.lua` file is not loaded by `meta.xml` and should not be used for configuration.

Restart `eagleLoader` and any active map resources after changing this file.

## IMG archive scanning

```xml
<img names="dff,col,txd,custom" max="64" />
```

| Attribute | Purpose |
| --- | --- |
| `names` | Comma-separated archive base names searched inside each map resource's `imgs/` directory. |
| `max` | Highest numbered variant checked for every base name. A value of `64` checks the unnumbered archive plus `_1` through `_64`. |

Maps with nonstandard archive names should provide their own `eagleLoader-imgs.xml`; see [[IMG archives|IMG-archives]].

## Streaming

```xml
<streaming
    removeDefaultMap="true"
    removeDefaultInteriors="true"
    allocateDefaultIDs="true"
    capAt19999="true"
    highDefLODs="false"
    preferStaticBuildings="true"
    buildingPoolHeadroom="2048"
    memoryAllocation="1024"
    bufferAllocation="512"
    drawDistanceMultiplier="1" />
```

| Attribute | Purpose |
| --- | --- |
| `removeDefaultMap` | Removes the stock San Andreas world and lowers the default water level. |
| `removeDefaultInteriors` | Removes stock interiors together with the world. Set to `false` to retain them. |
| `allocateDefaultIDs` | Allows the stock San Andreas model-ID pool to be used as a fallback. |
| `capAt19999` | Rejects extended custom IDs above `19999` and falls back to the traditional pool. |
| `highDefLODs` | Uses each high-detail model as its own LOD and skips separate LOD definitions. |
| `preferStaticBuildings` | Promotes safe, static, dimension-0 `<object>` placements to the faster building pool. Physics and object-only placements remain objects. |
| `buildingPoolHeadroom` | Keeps this many spare building slots above the estimated map requirement. |
| `memoryAllocation` | Streaming memory budget in MB. |
| `bufferAllocation` | Streaming buffer size in MB. |
| `drawDistanceMultiplier` | Multiplies every definition's `lodDistance`. Values below `1` improve performance; values above `1` extend view range. |

The shipped configuration uses the values shown above. Very large memory values require a compatible MTA 1.6 client build.

Ordinary custom definitions never receive fallback IDs that MTA identifies as
stock physics objects. This prevents inherited traffic-light, breakable-prop,
or other hard-coded GTA behavior. A definition that intentionally needs stock
behavior should opt into it with `nativeModel`; see [[Physics]].

## Debug options

```xml
<debug
    streamDebug="false"
    disableLOD="false"
    forceObject="false"
    modelCrashDebug="false"
    modelCrashDebugRate="25"
    streamFlightRecorder="false"
    despawnDebug="false" />
```

| Attribute | Purpose |
| --- | --- |
| `streamDebug` | Prints verbose streaming messages. |
| `disableLOD` | Disables LOD linking. |
| `forceObject` | Creates all placements as objects, useful while editing or diagnosing the building pool. |
| `modelCrashDebug` | Replaces normal placement with a model-by-model crash-finder loop at the origin. |
| `modelCrashDebugRate` | Delay in milliseconds between crash-finder spawn attempts. |
| `streamFlightRecorder` | Records streamed objects and buildings to `stream_flight_recorder.log`. |
| `despawnDebug` | Immediately destroys each crash-finder object after it streams in. |

See [[Debugging]] before enabling the crash finder on a live server.

## Crash zones

Crash zones can mark or skip a known problem area. The `resource` filter is optional.

```xml
<crashZones>
    <zone
        name="Problem block"
        resource="your_map_resource"
        x="100"
        y="200"
        z="20"
        radius="75"
        skip="true"
        blip="true" />
</crashZones>
```

- `skip="true"` prevents placements inside the radius from being created.
- `blip="true"` adds a red blip and radar area for retesting.
- Omitting `resource` applies the zone to every Eagle Loader map.

## Moving LOD attachments

List models whose LOD should physically follow a moving parent:

```xml
<lodAttach>
    <model name="Tram" />
</lodAttach>
```

## Alpha-fix shader

```xml
<alphaFix enable="true" experimental="false">
    <pattern value="*plant*" />
    <pattern value="*grass*" />
    <pattern value="*foliage*" />
</alphaFix>
```

- `enable` controls the alpha-fix shader globally.
- `experimental` selects the alternate shader implementation.
- Each `pattern` is a world-texture name pattern; MTA wildcards are supported.

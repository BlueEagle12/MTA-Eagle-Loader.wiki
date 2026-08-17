# Debugging

Eagle Loader 4.02 includes targeted diagnostics for missing assets, streaming problems, cleanup failures, and client crashes.

## Enable diagnostics

Edit `eagleLoader/config.xml`, not `config.lua`:

```xml
<debug
    streamDebug="true"
    disableLOD="false"
    forceObject="false"
    modelCrashDebug="false"
    modelCrashDebugRate="25"
    streamFlightRecorder="false"
    despawnDebug="false" />
```

Restart `eagleLoader` and the affected map after changing these settings. Enable only the diagnostics needed for the current test.

| Setting | Use it when |
| --- | --- |
| `streamDebug` | An element does not receive its expected model or streaming state. |
| `disableLOD` | You suspect an HD/LOD link is wrong. |
| `forceObject` | You suspect building-pool promotion or `createBuilding` behavior. |
| `modelCrashDebug` | Loading one of the custom models crashes the client. |
| `modelCrashDebugRate` | The crash-finder needs a slower interval for observation. |
| `streamFlightRecorder` | A crash appears related to models streaming near the player. |
| `despawnDebug` | The crash may occur while an object is removed after streaming. |

## Useful commands

| Command | Description |
| --- | --- |
| `/findid <id>` | Shows the requested model, stock fallback, owner resource, definition, and active matching elements. |
| `/nearbyobjects [radius]` | Lists nearby objects. The default radius is `35`. |
| `/nearbybuildings [radius]` | Lists nearby buildings. The default radius is `35`. |

Command output appears in chat, and `/findid` also writes to the client console.

## Model crash finder

Set `modelCrashDebug="true"` when the client crashes while loading a map. Normal map placement is bypassed, every logical model is queued, and models are tested one at a time at the world origin.

Typical output:

```text
Trying to spawn object ID garage_door_1 using model 20001 at index 5/250
Spawned object ID garage_door_1 using model 20001 at index 5/250
Trying to spawn object ID damaged_model using model 20002 at index 6/250
```

If the client crashes, the final `Trying to spawn` entry usually identifies the model being tested.

The crash finder uses:

- `spawned_objects.log` to remember models that survived a test
- `skip_objects.log` for logical IDs that should be skipped manually
- `model_crash_debug.log` on the server for timestamped attempts and results

Remove or archive `spawned_objects.log` when you need to retest every model from the beginning.

## Flight recorder

Set `streamFlightRecorder="true"` to append each object/building stream-in event to `stream_flight_recorder.log`. Each row includes tick count, element type, model, logical ID, object position, player position, and distance.

This is useful when a native crash occurs shortly after entering a particular area.

## Generated logs

| File | Side | Contents |
| --- | --- | --- |
| `debug.txt` | Client | Loader messages collected during the current map load. |
| `stream_flight_recorder.log` | Client | Optional stream-in history. |
| `spawned_objects.log` | Client | Crash-finder models confirmed safe. |
| `skip_objects.log` | Client | Manually skipped crash-finder IDs. |
| `model_crash_debug.log` | Server | Crash-finder attempts reported by clients. |
| `player_disconnect_locations.log` | Server | Last sampled position when a player disconnects. |

## Common messages

### `<TYPE>: <NAME> could not be found!`

The file is missing, has different capitalization, is in the wrong directory, or is absent from `meta.xml`.

### `<TYPE>: <NAME> could not be loaded!`

The file was found but MTA could not parse it. Check the DFF, COL, or TXD with a RenderWare-capable tool.

### `Model ID <ID> not found in cache (Default)`

The placement ID does not match a loaded definition, known stock model name, or valid numeric model ID. Use `/findid <id>` and confirm the map resource loaded its `.definition` file.

### `MALFORMED WATER - <line>`

The water row contains fewer than 29 numeric values. Re-export or repair that quad.

### IMG override warnings

Confirm `eagleLoader-imgs.xml` is valid, registered as a client file, and lists the exact archive base names present in `imgs/`.

## Reporting a problem

Open an issue in [BlueEagle12/MTA-Eagle-Loader](https://github.com/BlueEagle12/MTA-Eagle-Loader/issues) and include:

- Eagle Loader and MTA client versions
- the relevant `.definition` and `.map` rows
- the last debug or crash-finder lines
- whether individual assets or IMG archives are used
- a minimal test resource when the assets can be shared

For live help, join the [Black Bear Studios Discord](https://discord.gg/q8ZTfGqRXj).

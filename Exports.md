# Exports

Eagle Loader exposes client and server functions through MTA's resource export system.

## Client exports

### `streamObject`

```lua
local object = exports.eagleLoader:streamObject(
    id,
    x, y, z,
    rotX, rotY, rotZ,
    interior,
    dimension,
    lodParent,
    uniqueID,
    ignoreStream
)
```

Creates a client-side object using a logical Eagle Loader ID, stock model name, or numeric model ID.

### `streamBuilding`

```lua
local building = exports.eagleLoader:streamBuilding(
    id,
    x, y, z,
    rotX, rotY, rotZ,
    interior,
    lodParent,
    uniqueID,
    ignoreStream
)
```

Creates a client-side building. Buildings do not support dimensions; use `streamObject` for dimension-specific elements.

### `setElementStream`

```lua
exports.eagleLoader:setElementStream(element, newModel)
```

Assigns a logical Eagle Loader ID, stock model name, or numeric model ID to an existing client element.

Setting an element's ID to a loaded logical model name also activates Eagle Loader's normal client ID-change handling:

```lua
setElementID(object, "custom_model")
```

### `loadMapDefinitions`

```lua
exports.eagleLoader:loadMapDefinitions(
    resourceName,
    definitions,
    last,
    onDefinitionsReady
)
```

Advanced asynchronous API used to register and load a table of definition attributes. `onDefinitionsReady` is called after the definitions finish loading. Normal map resources should use `.definition` files instead.

### `unloadMapDefinitions`

```lua
exports.eagleLoader:unloadMapDefinitions(resourceName, onComplete)
```

Begins cleanup for a map resource. Cleanup includes map elements, LOD tracking, model allocations, overrides, IMG links, water, and per-resource caches. Normal resource stops are handled automatically.

## Server exports

### `streamObject`

```lua
local object = exports.eagleLoader:streamObject(
    id,
    x, y, z,
    rotX, rotY, rotZ,
    interior,
    isLowLOD
)
```

Creates a synced placeholder object and assigns the logical ID. Follow it with the server `setElementStream` export to request the final model on connected clients:

```lua
local object = exports.eagleLoader:streamObject("custom_model", 0, 0, 10)
exports.eagleLoader:setElementStream(object, "custom_model")
```

### `streamBuilding`

```lua
local building = exports.eagleLoader:streamBuilding(
    id,
    x, y, z,
    rotX, rotY, rotZ,
    interior
)
```

Creates a synced placeholder building and assigns the logical ID. Follow it with the server `setElementStream` export to request the final model on connected clients.

### `setElementStream`

```lua
local sent = exports.eagleLoader:setElementStream(element, newModel)
```

Requests that every client apply `newModel` to the synced object or building. Returns the result of `triggerClientEvent`.

### `getMaps`

```lua
local maps = exports.eagleLoader:getMaps()
```

Returns a sorted list of running resources that contain `eagleZones.txt`.

## Notes

- Omitted coordinates and rotations fall back to `0` in the streaming creators.
- Client-side objects are visible only to that client. Use server exports for synchronized elements.
- Use logical IDs consistently so resource-scoped model ownership and cleanup work as intended.

# Radar-Core

Eagle Loader maps use [BlueEagle12/Radar-Core](https://github.com/BlueEagle12/Radar-Core) as their shared radar backend.

Radar-Core centralizes minimap and big-map rendering, custom map textures, blips, waypoint support, labels, radar areas, and optional circular masking. Keeping radar logic in one resource allows fixes and improvements to apply across maps without copying the renderer into every map resource.

## Resource roles

- `Radar_Core` contains the shared radar code and UI assets.
- `Radar_Files` is the default config provider and owns the active map texture and settings.
- A map may provide a different config/files resource and ask Radar-Core to use it.

## Recommended start order

```text
start eagleLoader
start Radar_Files
start Radar_Core
start your_map_resource
```

When a map supplies its own radar config, start that resource before `Radar_Core` or switch to it after both resources are running.

## Selecting a config resource

```lua
exports.Radar_Core:setRadarConfigResource("My_Map_Radar_Files")
```

Return to the default provider:

```lua
exports.Radar_Core:resetRadarConfigResource()
```

Read the active provider:

```lua
local resourceName = exports.Radar_Core:getRadarConfigResource()
```

## Map guidance

- Do not copy Radar-Core rendering logic into individual map resources.
- Put map-specific textures and settings in a separate radar config resource.
- Keep the shared engine resource named `Radar_Core` unless all consumers are updated.
- Consult the [Radar-Core repository](https://github.com/BlueEagle12/Radar-Core) for current exports and config details.

# Creating a Map

This guide covers the resource layout expected by [Eagle Loader 4.02](https://github.com/BlueEagle12/MTA-Eagle-Loader).

## Requirements

- MTA:SA client `1.6.0-9.22676` or newer
- `eagleLoader` started before the map resource
- One `.definition` file and one `.map` file for each zone

## Resource structure

```text
your_map_resource/
├── meta.xml
├── eagleZones.txt
├── textures/
│   └── shared.txd
├── zones/
│   └── downtown/
│       ├── downtown.definition
│       ├── downtown.map
│       ├── dff/
│       │   └── custom_building.dff
│       └── col/
│           └── custom_building.col
├── imgs/                    # Optional
│   ├── dff.img
│   ├── col.img
│   └── txd.img
├── eagleLoader-imgs.xml     # Optional; custom IMG names
└── water.dat                # Optional
```

## `meta.xml`

Every file read by the client must be registered in the map resource's `meta.xml`.

```xml
<meta>
    <info
        type="map"
        name="Example Eagle Map"
        author="Your Name"
        version="1.0" />

    <file src="eagleZones.txt" type="client" />
    <file src="textures/shared.txd" type="client" />
    <file src="zones/downtown/downtown.definition" type="client" />
    <file src="zones/downtown/downtown.map" type="client" />
    <file src="zones/downtown/dff/custom_building.dff" type="client" />
    <file src="zones/downtown/col/custom_building.col" type="client" />
</meta>
```

Register `imgs/*.img`, `eagleLoader-imgs.xml`, and `water.dat` only when the resource contains them.

## `eagleZones.txt`

List one zone directory name per line:

```text
downtown
beach
littlehaiti
```

The directory and both zone files must use the same name:

```text
zones/downtown/downtown.definition
zones/downtown/downtown.map
```

### Optional offsets

The first lines may shift every map placement or water quad:

```text
#offset 0,0,-15
#waterOffset 0,0,-15
downtown
```

Both directives must appear before the first zone name. A map file can also define its own placement offset with an `<info>` node; see [[Map files|.map-Files]].

## Assets

For individual files:

- DFF: `zones/<zone>/dff/<name>.dff`
- COL: `zones/<zone>/col/<name>.col`
- TXD: `textures/<name>.txd` or `zones/<zone>/txd/<name>.txd`

File names may be written with or without their extension in a definition. If `dff` or `col` is omitted, Eagle Loader tries the definition's `id` as the file name.

For IMG-based maps, see [[IMG archives|IMG-archives]].

## Definitions and placements

A definition connects a logical model name to its assets:

```xml
<zoneDefinitions>
    <definition
        id="custom_building"
        dff="custom_building"
        col="custom_building"
        txd="shared"
        lodDistance="250" />
</zoneDefinitions>
```

The map file places that logical model in the world:

```xml
<map>
    <building
        id="custom_building"
        posX="100"
        posY="200"
        posZ="20"
        rotX="0"
        rotY="0"
        rotZ="90" />
</map>
```

Continue with:

- [[Definition files|.definition-Files]]
- [[Map files|.map-Files]]
- [[Physics]]
- [[Object flags|Flag-reference]]

## Optional water

Place an exported `water.dat` in the resource root and register it as a client file. Eagle Loader accepts water-quad rows containing at least 29 numeric values. Use `#waterOffset` when the water and geometry need different vertical or horizontal adjustments.

## Radar

Maps use [BlueEagle12/Radar-Core](https://github.com/BlueEagle12/Radar-Core) as their shared radar backend. Radar artwork and settings belong in a separate config resource, usually named `Radar_Files`; see [[Radar-Core]].

## Start order

```text
start eagleLoader
start Radar_Files
start Radar_Core
start your_map_resource
```

If the map does not provide custom radar files, start the shared/default `Radar_Files` resource instead.

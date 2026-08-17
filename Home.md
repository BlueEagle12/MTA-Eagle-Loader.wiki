# Eagle Loader Wiki

Eagle Loader is a map and asset streaming resource for Multi Theft Auto: San Andreas. It loads custom map definitions, assigns model IDs, streams DFF/COL/TXD assets, manages LODs, and cleans up map-owned resources when a map stops.

- Current version: **4.02**
- Minimum client version: **MTA:SA 1.6.0-9.22676**
- Repository: [BlueEagle12/MTA-Eagle-Loader](https://github.com/BlueEagle12/MTA-Eagle-Loader)

## Start here

1. Install the `eagleLoader` resource in your server's `resources` directory.
2. Start `eagleLoader` before any map resource that uses it.
3. Follow [[Creating a map|Creating-a-map]] to create the resource structure.
4. Add your models to [[definition files|.definition-Files]] and placements to [[map files|.map-Files]].

```text
start eagleLoader
start your_map_resource
```

## Documentation

- [[Creating a map|Creating-a-map]]
- [[Definition files|.definition-Files]]
- [[Map files|.map-Files]]
- [[Physics]]
- [[IMG archives|IMG-archives]]
- [[Configuration|Config]]
- [[Exports]]
- [[Object flags|Flag-reference]]
- [[Radar-Core]]
- [[Debugging]]

## Radar

Eagle Loader maps use [BlueEagle12/Radar-Core](https://github.com/BlueEagle12/Radar-Core) as their shared radar backend. See [[Radar-Core]] for the recommended resource layout and start order.

## Community

Join the [Black Bear Studios Discord](https://discord.gg/q8ZTfGqRXj) for support, project updates, and community discussion.

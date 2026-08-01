# IMG Archives

Eagle Loader can stream DFF, COL, and TXD files from IMG archives instead of downloading thousands of individual assets.

## Standard archive names

Place archives in the map resource's `imgs/` directory:

```text
imgs/
├── dff.img
├── col.img
├── txd.img
├── custom.img
├── dff_1.img
└── dff_2.img
```

The default base names are `dff`, `col`, `txd`, and `custom`. Numbered variants use an underscore: `dff_1.img`, `dff_2.img`, and so on.

Register every archive as a client file:

```xml
<file src="imgs/dff.img" type="client" />
<file src="imgs/col.img" type="client" />
<file src="imgs/txd.img" type="client" />
```

The global scan names and maximum suffix are configured in `eagleLoader/config.xml`; see [[Configuration|Config]].

## Custom archive names

When a map uses names outside the global list, add `eagleLoader-imgs.xml` to the map resource root:

```xml
<eagleLoader>
    <img name="city_models" max="0" />
    <img name="city_collision" max="0" />
    <img names="city_textures,city_props" max="4" />
</eagleLoader>
```

- `name` adds one archive base name.
- `names` adds a comma-separated list.
- `max="0"` checks only the unnumbered archive.
- `max="4"` checks the unnumbered archive and `_1` through `_4`.

Register the override and archives in `meta.xml`:

```xml
<file src="eagleLoader-imgs.xml" type="client" />
<file src="imgs/city_models.img" type="client" />
<file src="imgs/city_collision.img" type="client" />
<file src="imgs/city_textures.img" type="client" />
```

When a valid override contains at least one `<img>` entry, it replaces the global base-name list for that map resource.

## Asset lookup

Definitions continue to reference the asset name inside the archive:

```xml
<definition
    id="city_tower"
    dff="city_tower"
    col="city_tower"
    txd="city_shared"
    lodDistance="300" />
```

Eagle Loader searches loaded IMG contents before looking for individual files. Archive file matching is case-insensitive, but consistent lower-case names are recommended.

## Troubleshooting

- Confirm the IMG and `eagleLoader-imgs.xml` are registered as client files.
- Confirm archive base names exactly match the files in `imgs/`.
- Use underscore-numbered variants such as `dff_1.img`, not `dff1.img`.
- Check `debug.txt` and the client debug console for archive enumeration or asset-link errors.
- Restart the map resource after changing its IMG config; Eagle Loader reloads the per-resource list on the next start.

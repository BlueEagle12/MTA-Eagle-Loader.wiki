# 🗺️ Creating a Map with Eagle Loader

This guide explains how to structure and load a custom map using [Eagle Loader](https://github.com/BlueEagle12/MTA-SA---Eagle-Loader) in Multi Theft Auto: San Andreas (MTA:SA).

---

## 📄 `meta.xml`

Create a `meta.xml` file and add the following:

```xml
<meta>
    <info type="script" name="Map_Name" author="Author" description="Description" version="1"/>
</meta>
```

---

## 🧾 `eagleZones.txt`

Create a file named `eagleZones.txt` in the root of your resource and list the zone names separated by **spaces**:

```
downtown
beach
littlehaiti
```

---

## 📁 File Structure

```
your-resource/
│
├── meta.xml
├── eagleZones.txt
├── textures/
│   └── *.txd
├── zones/
│   └── zonename/
│       ├── dff/*.dff
│       └── col/*.col
├── imgs/
│   ├── dff.img
│   ├── col.img
│   └── txd.img
└── client.lua (optional for testing/debugging)
```

---

## TXD Files

1. Place `.txd` files in the `textures/` folder  
2. Register entries in `meta.xml`:

```xml
<file src="textures/txdName.txd" type="client" />
```

---

## DFF Files

1. Place `.dff` files in `zones/zonename/dff/`  
2. Register entries in `meta.xml`:

```xml
<file src="zones/downtown/dff/dffName.dff" type="client" />
```

---

## COL Files

1. Place `.col` files in `zones/zonename/col/`  
2. Register entries in `meta.xml`:

```xml
<file src="zones/downtown/col/colName.col" type="client" />
```

---

## IMG Support (Alternative Method)

Instead of using individual files, you can use `.img` archives for better performance.

1. Place `.img` files in the `imgs/` folder  
2. Use the following names: `dff.img`, `col.img`, `txd.img`  
   - You may use numbered files like `dff1.img`, `col2.img`, etc.

3. Register them in `meta.xml`:

```xml
<file src="imgs/dff.img" type="client" />
<file src="imgs/col.img" type="client" />
<file src="imgs/txd.img" type="client" />

<!-- Optional numbered variants -->
<file src="imgs/dff1.img" type="client" />
<file src="imgs/col1.img" type="client" />
<file src="imgs/txd1.img" type="client" />
```

---

##  Definitions & Map Files

For an explanation of how to make your definition and map files, refer to the documentation below:

- [.definition Files Documentation](https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki/.definition-Files)
- [.map Files Documentation](https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki/.map-Files)

# Creating a Map

## `meta.xml`
Create a `meta.xml` file and add the following content:

```xml
<meta>
    <info type="script" name="Vice_City" author="Blue Eagle" description="Blender Converted Map" version="1" eagleLoad="1" />
</meta>
```

## `eagleZones.txt`
Create a file named `eagleZones.txt` and list your desired zone names, separated by spaces.

## Content

### TXDs
1. Place `.txd` files in `textures`
2. Add the entries to your `meta.xml`:
```xml
<file src="textures/txdName.txd" type="client" />
```

### DFFs
1. Place `.dff` files in `zones/zonename/dff`
2. Add the entries to your `meta.xml`:
```xml
<file src="zones/downtown/dff/dffName.dff" type="client" />
```

### COLs
1. Place `.col` files in `zones/zonename/col`
2. Add the entries to your `meta.xml`:
```xml
<file src="zones/downtown/col/colName.col" type="client" />
```

### IMG (Optional)
IMG Support (Alternative Method)
Instead of using individual files, you can use .img archives for better performance.

1. Place .img files in the imgs/ folder
    Use the following names: dff.img, col.img, txd.img

    You may use numbered files like dff1.img, col2.img, etc.

2. Add the entries to your `meta.xml`:

```xml
<file src="imgs/dff.img" type="client" />
<file src="imgs/col.img" type="client" />
<file src="imgs/txd.img" type="client" />
<!-- or numbered -->
<file src="imgs/dff1.img" type="client" />
<file src="imgs/col1.img" type="client" />
<file src="imgs/txd1.img" type="client" />
```

## `.definition` and `.map` Files
For detailed formatting and usage instructions, refer to the following documentation:

- [[.definition Files Documentation](https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki/.definition-Files)](https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki/.definition-Files)
- [[.map Files Documentation](https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki/.map-Files)](https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki/.map-Files)


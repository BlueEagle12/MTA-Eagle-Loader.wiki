# Creating a map

## meta.xml
> Create the file and place this in it


`<meta>`

`	<info type="script" name="Vice_City" author="Blue Eagle" description="Blender Converted Map" version="1" eagleLoad="1" />`

`</meta>`

## eagleZones.txt
> Create the file, and put whatever zone names you want separated by spaces

## Content
### TXDs
1. > Place in zones/zonename/txd
2. > Add the dictionary to the meta
3. `	<file src="zones/downtown/dff/dffName.dff" type="client" />`
### DFFs
1. > Place in zones/zonename/dff
2. > Add the dictionary to the meta
3. `	<file src="zones/downtown/txd/txdName.txd" type="client" />`
### COLs
1. > Place in zones/zonename/col
2. > Add the dictionary to the meta
3. `	<file src="zones/downtown/col/colName.col" type="client" />`

## .definitions and .maps
See 

https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki/.definition-Files

https://github.com/BlueEagle12/MTA-SA---Eagle-Loader/wiki/.map-Files


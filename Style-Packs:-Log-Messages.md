You can obtain helpful information about Style Pack loading through the logs, whenever you enter a world or reload the resources.
These messages look like this:



### NO STYLE PACK/ EMPTY STYLE PACK(S):
```
[07:37:48] [Render thread/INFO]:Loading city templates from datapacks
[07:37:48] [Render thread/INFO]:Successfully loaded 0 city templates from datapacks
[07:37:48] [Render thread/WARN]:Datapacks have not provided all needed city templates; Loaded 264 fallback city templates
```

### INCOMPLETE STYLE PACK(S):
```
[08:37:48] [Render thread/INFO]:Loading city templates from datapacks
[08:37:48] [Render thread/INFO]:Successfully loaded 15 city templates from datapacks
[08:37:48] [Render thread/WARN]:Datapacks have not provided all needed city templates; Loaded 216 fallback city templates
```

### COMPLETE STYLE PACK(S):
```
[09:37:48] [Render thread/INFO]:Loading city templates from datapacks
[09:37:48] [Render thread/INFO]:Successfully loaded 71 city templates from datapacks
[09:37:48] [Render thread/INFO]:All needed city templates have been provided; No additional fallback city templates were loaded
```

These messages will appear in the log on world load or resource reload, usually right after 
```
[Render thread/INFO]:Loaded 30 recipes
[Render thread/INFO]:Loaded 3757 advancements
``` 
and right before a potential [Experimental Settings](https://minecraft.wiki/w/Data_pack#Experimental_Settings) warning screen and the
`[Server thread/INFO]:Starting integrated minecraft server version 1.20.1` message.

**Note that the sum of the loaded templates and the fallback templates is not always the same, since a rotating template can replace multiple fallback templates.**

In addition to these info messages, there can be errors in between that occur during the loading process:

## City Template Pool Loading Errors
* `Found json file with invalid name Y at city_template_pool/house`  
In the folder meant for houses, a file was found whose name doesn´t match the naming pattern of `XXXZZZ.json`, with XXX and ZZZ each being one of `012`, `016`, `020`, `024`, `028` or `032`

* `Found json file with invalid name Y at city_template_pool/street`  
In the folder meant for streets, a file was found whose name is none of the permitted `straight.json`, `curve.json`, `branch.json`, `crossing.json`, `level_crossing.json`

* `Found json file with invalid name Y at city_template_pool/train`  
In the folder meant for railway tracks, a file was found whose name is none of the permitted `straight.json`, `curve.json`, `branch.json`, `crossing.json`  
_Might also be printed instead of the following one due to a bug_

* `Found json file with invalid name Y at city_template_pool/path`  
In the folder meant for path tiles, a file was found whose name is not `004004.json`

* `Found json file with invalid name Y at city_template_pool/special`  
In the folder meant for compound structure template pools, a file was found whose name is not `bridge.json` or `station.json`

* `Found City Template Pool folder with invalid name Y`  
In the `city_template_pool` folder, there is a subfolder whose contents are ignored. Move them to the `custom` folder to remove this warning

* `Invalid nbt file without 'directions' field found at city_template_pool/...`  
The referenced file is missing a `directions` field declaring generation behavior for different orientations

* `Invalid nbt file location of element with direction Y found at city_template_pool/...`  
The referenced file contains an element for direction Y that is missing a `location` field declaring a structure location

* `Invalid direction name Y found at city_template_pool/...`  
The referenced file contains an unknown direction id. Known ids are `n`, `s`, `w`, `e`, `north`, `south`, `east`, `west`, `x`, `z`, `rotate` = `rotate_n` = `rotate_z`, `alt_rotate` = `rotate_x` = `rotate_w`

* `Invalid nbt file without 'elements' field found at city_template_pool/...`  
The referenced file is missing an `elements` field declaring multiple options of generating the structure

* `Invalid City template pool location Y referenced in city_template_pool/...`  
The referenced file references a City template pool that does not exist (at that location)
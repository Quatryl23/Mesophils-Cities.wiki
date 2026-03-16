**City Template Pools are always placed inside the `data/[pack id]/worldgen/city_template_pool` folder**

City Template Pools set the generation rules for simple structures in the City, such as houses, streets, train routes. For complex structures, like bridges or train stations, one City Template Pool is required for every 48x48 blocks (3x3 chunks) part and additionally a [special pool](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Multi%E2%80%90Part-City-Template-Pool) referencing the City Template Pool of each part.
City Template Pools always specify a list of entiries based on a resource location of the template to spawn and optionally additional height and processor list parameters.

# Syntax
```
{
    "default_height": 61,
    "processors": "mesophils_cities:rotate",
    "directions": {
        "alt_rotate": {
            "default_height": 63,
            "processors": "mesophils_cities_classic:random_beds",
            "elements": [
                {
                    "location": "mesophils_cities_classic:street/street_straight_1",
                    "height": 62,
                    "processors": ["mesophils_cities_classic:diorite_replace", "mesophils_cities_classic:create_stone_variation"]
                }
            ]
        }
    }
}
```
`default_height`: The height used for all structures that don´t have a `height` field.  

`height`: The height for one structure, overrides `default_height`.  

`processors`: The [structure processor lists](https://minecraft.wiki/w/Processor_list) applied when placing the structure. Can be one processor list or a list of processor lists. For each structure, the processor lists of that structure, the direction pool and the whole pool are combined to get the final processor list that is applied.  
 
`directions`: List of pools that apply to specific orientations of the structure. Use `rotate` or `alt_rotate` (depends on the rotation of the saved structure) to apply to all orientations, `x` and `z` for structures on the two axes and `north`, `south`, `east` and `west` for that exact orientation.  

`elements`: List of structures, optionally with height and processors set

# Templates

## Street
File Name: `straight.json`, `curve.json`, `branch.json`, `crossing.json` and `level_crossing.json`
* Replace `STYLE_PACK_NAME`, `STRUCTURE_NAME` and `HEIGHT`
* Replace `rotate` with `alt_rotate` if needed, probably only in `straight.json`
```
{
    "directions": {
        "rotate": {
            "elements": [
                {
                    "location": "STYLE_PACK_NAME:street/STRUCTURE_NAME",
                    "height": HEIGHT,
                }
            ]
        }
    }
}
```
## Train
File Name: `straight.json`, `curve.json`, `branch.json` and `crossing.json`
* Replace `STYLE_PACK_NAME`, `STRUCTURE_NAME` and `HEIGHT`
* Replace `rotate` with `alt_rotate` if needed, probably only in `straight.json`
```
{
    "directions": {
        "rotate": {
            "elements": [
                {
                    "location": "STYLE_PACK_NAME:train/STRUCTURE_NAME",
                    "height": HEIGHT,
                }
            ]
        }
    }
}
```
## Bridge (Piece)
File Name: `bridge_main.json`, `bridge_left.json` and `bridge_right.json` OR `bridge_main_[NUMBER].json`, `bridge_left_[NUMBER].json` and `bridge_right_[NUMBER].json` (when having 2+ bridges)
* Replace `STYLE_PACK_NAME`, `STRUCTURE_NAME`, `HEIGHT` and `NUMBER`
* You can remove `bridge_NUMBER/` if only using one bridge (of course this needs to correspond to your structure of the `structures` folder)
```
{
    "directions": {
        "north": {
            "elements": [
                {
                    "location": "STYLE_PACK_NAME:street/bridge/bridge_NUMBER/STRUCTURE_NAME",
                    "height": HEIGHT,
                }
            ]
        }
    }
}
```
## Station (Piece)
File Name: `station_[X][Z].json` or `station_[NUMBER]_[X][Z].json` to handle multiple station alternatives. `[X]` and `[Z]` should describe the relative position of the piece in the whole structure. `[X]` ranges from 0 to 2 and `[Z]` from 0 to 4 (15 total pieces)
* Replace `STYLE_PACK_NAME`, `STRUCTURE_NAME`, `HEIGHT` and `NUMBER`
* You can remove `bridge_NUMBER/` if only using one bridge (of course this needs to correspond to your structure of the `structures` folder)
```
{
    "directions": {
        "north": {
            "elements": [
                {
                    "location": "STYLE_PACK_NAME:station/station_NUMBER/STRUCTURE_NAME",
                    "height": HEIGHT,
                }
            ]
        }
    }
}
```
## Path
File Name: `path_004004.json`
* Replace `STYLE_PACK_NAME` and `HEIGHT`
```
{
    "directions": {
        "rotate": {
            "elements": [
                {
                    "location": "STYLE_PACK_NAME:path/path_004004_1",
                    "height": HEIGHT
                }

            ]
        }
    }
}
```

## House
File Name: `[X][Z].json`, with `[X]` and `[Z]` being the structure size along the respective axis. Make sure to always use 3 digits for `[X]` and 3 digits for `[Z]` (e.g. `016024.json` instead of `1624.json`). For the [Portal Houses](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Portal-Houses), `portal_house_x.json` and `portal_house_z.json`

* Replace `STYLE_PACK_NAME` and `HEIGHT`

* Replace `SIZE` with the structure size, exactly like the file name (without .json obviously)
```
{
    "directions": {
        "rotate": {
            "elements": [
                {
                    "location": "STYLE_PACK_NAME:house/house_SIZE_1",
                    "height": HEIGHT
                }

            ]
        }
    }
}
```
# Errors
[Potential City Template Pool loading errors](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Log-Messages#city-template-pool-loading-errors)
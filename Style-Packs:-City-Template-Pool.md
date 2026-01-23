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

`processors`: The structure processor lists applied when placing the structure. Can be one processor list or a list of processor lists. For each structure, the processor lists of that structure, the direction pool and the whole pool are added up to get the final processor list that is applied.  
 
`directions`: List of pools that apply to specific orientations of the structure. Use `rotate` or `alt_rotate` (depends on the rotation of the saved structure) to apply to all orientations, `x` and `z` for structures on the two axes and `north`, `south`, `east` and `west` for that exact orientation.  

`elements`: List of structures, optionally with height and processors set

# Templates

## Street
File Name: `straight.json`, `curve.json`, `branch.json` and `crossing.json`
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
## Train Track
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

# Errors
[Potential City Template Pool loading errors](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Log-Messages#city-template-pool-loading-errors)
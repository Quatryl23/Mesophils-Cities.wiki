Multi-Part City Template Pool refers to the json file specifing the [City Template Pools](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-City-Template-Pool) of the individual parts of large structures, currently the bridge and the train station, which are both placed inside the `data/[pack id]/worldgen/city_template_pool/special` folder

# Syntax
### Bridge (`bridge.json`)
```
{
    "elements": [{
        "directions": {
            "rotate": {
                "0-0": "custom/bridge_left_1",
                "1-0": "custom/bridge_main_1",
                "2-0": "custom/bridge_right_1"
            }
        }, 
           "weight": 3
    }, {
        "directions": {
            "x": {
                "0-0": "custom/bridge_left_2x",
                "1-0": "custom/bridge_main_2x",
                "2-0": "custom/bridge_right_2x"
            },
            "z": {
                "0-0": "custom/bridge_left_2z",
                "1-0": "custom/bridge_main_2z",
                "2-0": "custom/bridge_right_2z"
            }
        }
    }]
}
```
### Station (`station.json`)
```
{
    "elements": [{
        "directions": {
            "rotate": {
                "0-0": "custom/station_1_00",
                "0-1": "custom/station_1_01",
                "0-2": "custom/station_1_02",
                "0-3": "custom/station_1_03",
                "0-4": "custom/station_1_04",
                "1-0": "custom/station_1_10",
                "1-1": "custom/station_1_11",
                "1-2": "custom/station_1_12",
                "1-3": "custom/station_1_13",
                "1-4": "custom/station_1_14",
                "2-0": "custom/station_1_20",
                "2-1": "custom/station_1_21",
                "2-2": "custom/station_1_22",
                "2-3": "custom/station_1_23",
                "2-4": "custom/station_1_24"
            }
        }
    }]
}
```
`elements`: A list of one or multiple possible alternatives of the multi-part structure, each having a required `directions` field and an optional `weight`

`directions`: For one alternative of the structure, this field defines generation rules that apply to different orientations of the structure. Use `rotate` or `alt_rotate` (depends on the rotation of the saved structure) to apply to all orientations, `x` and `z` for structures on the two axes and `north`, `south`, `east` and `west` for that exact orientation.

`weight`: Defines the weight of one alternative of the structure, optional, defaults to 1

`[x]-[z]`: For one orientation, defines the template pool to generate a structure from as the piece at x, z. For bridges, there are only the three pieces `0-0`, `1-0` and `2-0`, for train stations these coordinates range from `0-0` to `2-4` (15 total pieces). The values must be resource locations of valid city template pools inside the `.../worldgen/city_template_pool` folder

# Templates
## Bridge
File Name: `bridge.json`
- Make sure to either
1. put the pools of the parts in the `custom` folder all named exactly like shown below (`bridge_left_1`, `bridge_main_1` and `bridge_right_1`)

or

2. rename the resource locations accordingly (`"[subfolder name]/[file name]"`)

- For your 2nd/3rd/4th... bridge, just replace the `1` with the correct number. If you reuse parts of another bridge, you will obviously have exceptions or just use a different pattern for numbering/naming the parts
```
{
    "elements": [{
        "directions": {
            "rotate": {
                "0-0": "custom/bridge_left_1",
                "1-0": "custom/bridge_main_1",
                "2-0": "custom/bridge_right_1"
            }
        }
    }]
}
```
## Train station
File Name: `station.json`
- Make sure to either
1. put the pools of the parts in the `custom` folder all named exactly like shown below (`station_1_01`, `station_1_02`, ... `station_1_24`)

or

2. rename the resource locations accordingly (`"[subfolder name]/[file name]"`)

- For your 2nd/3rd/4th... station, just replace the `1` in `station_1_...` with the correct number. If you reuse parts of another station, you will obviously have exceptions or just use a different pattern for numbering/naming the parts
```
{
    "elements": [{
        "directions": {
            "rotate": {
                "0-0": "custom/station_1_00",
                "0-1": "custom/station_1_01",
                "0-2": "custom/station_1_02",
                "0-3": "custom/station_1_03",
                "0-4": "custom/station_1_04",
                "1-0": "custom/station_1_10",
                "1-1": "custom/station_1_11",
                "1-2": "custom/station_1_12",
                "1-3": "custom/station_1_13",
                "1-4": "custom/station_1_14",
                "2-0": "custom/station_1_20",
                "2-1": "custom/station_1_21",
                "2-2": "custom/station_1_22",
                "2-3": "custom/station_1_23",
                "2-4": "custom/station_1_24"
            }
        }
    }]
}
```
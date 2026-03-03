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
                "0-0": "custom/station_1_11",
                "0-1": "custom/station_1_12",
                "0-2": "custom/station_1_13",
                "0-3": "custom/station_1_14",
                "0-4": "custom/station_1_15",
                "1-0": "custom/station_1_21",
                "1-1": "custom/station_1_22",
                "1-2": "custom/station_1_23",
                "1-3": "custom/station_1_24",
                "1-4": "custom/station_1_25",
                "2-0": "custom/station_1_31",
                "2-1": "custom/station_1_32",
                "2-2": "custom/station_1_33",
                "2-3": "custom/station_1_34",
                "2-4": "custom/station_1_35"
            }
        }
    }]
}
```
`elements`: A list of multiple possible alternatives of the multi-part structure, each having a required `directions` field and an optional `weight`

`directions`: For one alternative of the structure, this field defines generation rules that apply to different orientations of the structure. Use `rotate` or `alt_rotate` (depends on the rotation of the saved structure) to apply to all orientations, `x` and `z` for structures on the two axes and `north`, `south`, `east` and `west` for that exact orientation.

`weight`: Defines the weight of one alternative of the structure, optional, defaults to 1

`[x]-[y]`: For one orientation, defines the template pool to generate a structure from as the piece at x, y. For bridges, there are only the three pieces `0-0`, `1-0` and `2-0`, for train stations these coordinates range from `0-0` to `2-4` (15 total pieces). The values must be resource locations of valid city template pools inside the `.../worldgen/city_template_pool` folder

# Templates

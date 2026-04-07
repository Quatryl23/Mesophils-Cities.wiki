`mesophils_cities:unprotected_blocks`

Structure processor that keeps all existing blocks from being overwritten by the structure except for the specified ones. Designed to do the opposite of the [`minecraft:protected_blocks`](https://minecraft.wiki/w/Processor_list#protected_blocks) Processor

# Syntax (In a `processor_list` file)
```
[{
    "processor_type": "mesophils_cities:unprotected_blocks",
    "tag": "#mesophils_cities:city_ground"
}]
```
`"processor_type": "mesophils_cities:unprotected_blocks"`: Always required

`tag`: Block tag of the unprotected blocks

**Note: This processor might not work in data packs**
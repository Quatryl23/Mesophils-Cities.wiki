`mesophils_cities:instant_loot`

Structure processor that fills specified container blocks with loot from a specified loot table

# Syntax (In a `processor_list` file)
```
[{
    "processor_type": "mesophils_cities:instant_loot",
    "targets": "minecraft:chiseled_bookshelf",
    "loot_table": "mesophils_cities_classic:random_bookshelf"
}]
```
`"processor_type": "mesophils_cities:instant_loot"`: Always required

`targets`: Reference to one ore multiple blocks this processor should target. Can be a block ID, list of block IDs or a block tag ID

`loot_table`: Resource location of loot table to use as loot source

**Note: This processor might have issues to work with some blocks**
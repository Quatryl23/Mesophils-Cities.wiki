**Jigsaw City Template Pools are always placed inside the `data/[pack id]/worldgen/city_template_pool/jigsaw` folder**

Jigsaw City Template Pool (or Room Template Pool) refers to the json file referenced by [Jigsaw Blocks](https://minecraft.wiki/w/Jigsaw_Block) that are part of saved structure templates. It is based on and shares similarities with [Vanilla Template Pools](https://minecraft.wiki/w/Template_pool), but is very different due to its specific use for houses in the City. 

# Syntax
```
{
    "processors": "mesophils_cities_classic:random_terracotta",
    "add_parent_processors": true,
    "replace_existing_blocks": false,
    "elements": [
        { 
            "location": "mesophils_cities_classic:room/016020_1/apartment_1",
            "weight": 2,
            "processors": "mesophils_cities_classic:random_beds",
            "add_parent_processors": false,
            "replace_existing_blocks": true
        },
        { 
            "location": "mesophils_cities_classic:room/016020_1/apartment_2"
        },
        { 
            "location": "mesophils_cities_classic:room/016020_1/apartment_3"
        },
        { 
            "location": "mesophils_cities_classic:room/016020_1/apartment_4"
        },
        { 
            "location": "mesophils_cities_classic:room/016020_1/apartment_5"
        },
        { 
            "location": "mesophils_cities_classic:room/016020_1/apartment_6",
            "minimum_level": 2,
            "maximum_level": 5

        }
        
    ]
}
```
`elements`: List of possible alternatives to be connected to the Jigsaw Block, required  

`weight`: Weight of an alternative, altering its chance of being generated. Postive integer, defaults to 1 if omitted.  

`location`: Resource location of the structure template to generate, note that the target structure must contain a Jigsaw Block that can [connect](https://minecraft.wiki/w/Jigsaw_structure) to the Jigsaw block referencing the pool, required  

`processors`: The [structure processor lists](https://minecraft.wiki/w/Processor_list) applied when placing the structure. Can be one processor list or a list of processor lists. For each alternative, the `processors` of that alternative and the `processors` of the whole pool are combined to get the final processor list that is applied. Optional, defaults to an empty list  

`add_parent_processors`: If true, parent processors are applied as they were initialized for the parent structure (that contains the triggering Jigsaw Block). This particularly causes [Block Variation Processors](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Block-Variation-Processor) to replace the blocks of the jigsaw template following the same pattern as in the parent template. Optional. Defaults to true if no processors would be applied or to false if any processors would be applied without any processors of the parent structure involved  

`replace_existing_blocks`: If true, non-air blocks of the parent structure are replaced by the jigsaw template, if false, only air blocks are replaced while other existing blocks of the parent structure are preserved. Optional, defaults to true

`minimum_level` and `maximum_level`: Minimum/ maximum depth level for this alternative can generate. Jigsaw templates generated from a Jigsaw block in the building template have a depth level of 1 and other Jigsaw templates have a depth level that is the depth level of the template containing the Jigsaw block they generated from increased by 1. I you want to make a skyscraper/ tall building by repeatedly adding the same template that resembles one level of that building, you can control how many floors generate before the roof is generated on top. 

### Example: Skyscraper generation
This template pool generates a building with 10 floors of `lower_level`, then 20 floors that are randomly picked from `upper_level_1` and `upper_level_2`, with a 75% chance of `upper_level_1` generating, and then 10 additional floors that have a 20% chance to end in the `roof`
when generated. If the generation reaches level 41, the `roof` generates either way.
For this to work, the `level` templates need one Jigsaw Block facing down and one facing up that references this template pool. The `roof` template then only has one Jigsaw Block facing down and none facing up since the recursive generation should end there.
```
{
    "elements": [
        {
            "location":"skyscraper_demo:lower_level",
            "maximum_level": 10
        },
        {
            "location":"skyscraper_demo:upper_level_1",
            "weight": 3,
            "minimum_level": 11
            "maximum_level": 40
        },
        {
            "location":"skyscraper_demo:upper_level_2",
            "minimum_level": 11
            "maximum_level": 40
        },
        {
            "location":"skyscraper_demo:roof",
            "minimum_level": 30
        }
    ]
}
```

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
            "location": "mesophils_cities_classic:room/016020_1/apartment_6"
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

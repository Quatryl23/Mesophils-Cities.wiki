**Jigsaw City Template Pools are always placed inside the `data/[pack id]/worldgen/city_template_pool/jigsaw` folder**

Jigsaw City Template Pool refers to the json file referenced by [Jigsaw Blocks](https://minecraft.wiki/w/Jigsaw_Block) that are part of saved structure templates. It is based on and shares similarities with [Vanilla Template Pools](https://minecraft.wiki/w/Template_pool), but is very different due to its specific use for houses in the City. 

# Syntax
```
{
    "processors": "mesophils_cities_classic:merge_nodes",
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
**THIS WIKI SECTION IS CURRENTLY WORK IN PROGRESS. IT WILL BE EXPANDED SIGNIFICANTLY IN THE NEXT FEW WEEKS.**

**To have an example to follow, you can have a look at the [source code](https://github.com/Quatryl23/Mesophils-Cities-Classic) of the official Mesophil´s Cities Classic Style Pack. You can also copy the .json files to use as templates.**

# Style Pack Structure
```
[STYLE PACK NAME] ─┐
                   ├─ data ─┐
                   │        ├─ [STYLE PACK NAME] ─┐ 
                   │        │                     ├─ loot_tables ── ...
                   │        │                     │
                   │        │                     ├─ structures ── ...
                   │        │                     │
                   │        │                     ├─ tags ── ...
                   │        │                     │
                   │        │                     └─ worldgen ─┐
                   │        │                                  ├─ city_template_pool ─┐
                   │        │                                  │                      ├─ custom ── ...
                   │        │                                  │                      │
                   │        │                                  │                      ├─ house ─┐
                   │        │                                  │                      │         ├─ 012012.json
                   │        │                                  │                      │         ├─ 012016.json
                   │        │                                  │                      │         ├─ 012020.json
                   │        │                                  │                      │         ├─ 012024.json
                   │        │                                  │                      │         ├─ 012028.json
                   │        │                                  │                      │         ├─ 012032.json
                   │        │                                  │                      │         ├─ 016012.json
                   │        │                                  │                      │         ├─ 016016.json
                   │        │                                  │                      │        ...
                   │        │                                  │                      │         
                   │        │                                  │                      ├─ jigsaw ── ...
                   │        │                                  │                      │
                   │        │                                  │                      ├─ path ── path_004004.json
                   │        │                                  │                      │ 
                   │        │                                  │                      ├─ special ─┐
                   │        │                                  │                      │           ├─ bridge.json
                   │        │                                  │                      │           └─ station.json 
                   │        │                                  │                      │
                   │        │                                  │                      ├─ street ─┐
                   │        │                                  │                      │          ├─ branch.json
                   │        │                                  │                      │          ├─ crossing.json
                   │        │                                  │                      │          ├─ curve.json
                   │        │                                  │                      │          ├─ level_crossing.json
                   │        │                                  │                      │          └─ straight.json
                   │        │                                  │                      │
                   │        │                                  │                      └─ train ─┐
                   │        │                                  │                                ├─ branch.json
                   │        │                                  │                                ├─ crossing.json
                   │        │                                  │                                ├─ curve.json
                   │        │                                  │                                └─ straight.json
                   │        │                                  │
                   │        │                                  └─ processor_list ── ...
                   │        │
                   │        │
                   │        └─ minecraft ── worldgen ── template_pool ── ...
                   │                      
                   └─ pack.mcmeta
```

## Important Directories and files
**`*` represents your Style Pack´s name / id**

**Note that the Minecraft wiki pages are made for the latest version, so the behavior in 1.20.1 might differ**
| Directory/ File | Required for | Contains | Use case for Style Packs |  Learn more |
| ---             | ---          | ---      | ---                      | ---         |
|`*/pack.mcmeta` | ALWAYS REQUIRED | Datapack metadata |  | https://minecraft.wiki/w/Pack.mcmeta |
|`*/data/*/loot_tables` | CUSTOM LOOT | Loot tables (_json_) | Loot found in chests etc. in buildings | https://minecraft.wiki/w/Loot_table |
|`*/data/*/structures` | SAVED STRUCTURES | Structure files (_nbt_) | The buildings that generate in the City | https://minecraft.wiki/w/Structure_file |
|`*/data/*/tags` | CUSTOM TAGS | Tag files (_json_) | Grouped blocks or items, e.g. for reference in Structure Processors or Loot Tables | https://minecraft.wiki/w/Tag_(Java_Edition) |
|`*/data/*/worldgen/city_template_pool` | CITY GENERATION | Subfolders with different building types generated inside the city | Define what structure files may be placed for specific buildings, and how they are placed | |
|`*/data/*/worldgen/city_template_pool/house` | HOUSE GENERATION | House Template Pools (_json_) named after the house size: `xxxzzz.json` with `xxx` being the width of the entrance and opposite-entrance side, `zzz` of the other two sides. | Define what structures are placed as houses and how they are placed | |
|`*/data/*/worldgen/city_template_pool/path` | PATH GENERATION | One Path Template Pool (_json_) file named `path_004004.json` | Define what structures are used as 4x4 blocks path pieces | |
|`*/data/*/worldgen/city_template_pool/street` | STREET GENERATION | Five Street Template Pools (_json_) for different street shapes: `straight.json` : ─, │; `curve.json` : ┌, ┐, └, ┘; `branch.json` : ├, ┤, ┬, ┴; `crossing.json` : ┼; `level_crossing.json` : ╪, ╫; | Define what structures are used for street generation | |
|`*/data/*/worldgen/city_template_pool/train` | TRAIN GENERATION | Five Train Template Pools (_json_) for different track shapes: `straight.json` : ═, ║; `curve.json` : ╔, ╗, ╚, ╝; `branch.json` : ╠, ╣, ╦, ╩; `crossing.json` : ╬; | Define what structures are used for train track generation | |
|`*/data/*/worldgen/city_template_pool/special/bridge.json` | BRIDGE GENERATION | A specification of Template Pools used to provide structures for the three parts the bridge is divided into | Define bridge generation | |
|`*/data/*/worldgen/city_template_pool/special/station.json` | STATION GENERATION | A specification of Template Pools used to provide structures for the fifteen parts the train station is divided into | Define train station generation| |
|`*/data/*/worldgen/city_template_pool/jigsaw` | JIGSAW VARIATION | Any Jigsaw Template Pools used for variation of other structures, especially interior of houses | Specify what structures connect to jigsaw blocks inside of structures generated in the City |  |
|`*/data/*/worldgen/city_template_pool/custom` | ADDITIONAL POOLS | Template Pools you don´t want in other places. Pools placed here are ignored if not referenced elsewhere (like in `bridge.json` or `station.json`) | Template pools referenced in other pools | |
|`*/data/*/worldgen/processor_list` | STRUCTURE PROCESSORS | Lists of Structure Processors (_json_) | Modifying the way buildings generate | https://minecraft.wiki/w/Processor_list |
|`*/data/minecraft/worldgen/template_pool` | VANILLA STRUCTURE MODIFICATION | Template pools (_json_) overriding vanilla pools. | Add ruined City Portals to villages or other structures | https://minecraft.wiki/w/Template_pool |


Of course you can also use other datapack features for your Style Pack, those mentioned above are only the ones a Style Pack most likely to need

# Step-by-step instructions
[https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Pack-Creation:-Step-by-Step](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Pack-Creation:-Step%E2%80%90by%E2%80%90Step)
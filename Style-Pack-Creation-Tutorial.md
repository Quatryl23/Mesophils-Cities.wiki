## THIS WIKI SECTION IS CURRENTLY WORK IN PROGRESS. IT WILL BE EXPANDED SIGNIFICANTLY IN THE NEXT FEW WEEKS.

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

## IMPORTANT DIRECTORIES AND FILES:
| Directory/ File | Required if | Contains | Learn more |
| ---             | ---         | ---         | ---                 |
|`[STYLE PACK NAME]/pack.mcmeta` | ALWAYS | Datapack metadata | https://minecraft.wiki/w/Pack.mcmeta |


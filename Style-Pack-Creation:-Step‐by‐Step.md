_This step-by-step tutorial is designed to guide you through the process of creating a complete Style Pack. This does not mean that your Style Pack must be created exactly in that way or contain all the mentioned content._

As someone who already knows how Style Packs are created, I can´t be sure that I didn´t overlook or forget important details when writing this. If something is unclear to you, please ask for help by opening a new issue. This will help making the tutorial as good and accessible as possible. Thank you!
## Preparations
* Install the [Mesophil´s Cities Style Pack Builder World](https://www.curseforge.com/minecraft/worlds/mesophils-cities-builder-world)

## 1. Datapack creation
* Choose a name for your Style Pack
* Create a new folder with that name. This folder will later contain your whole Style Pack
* Inside of the created folder, create a file named `pack.mcmeta`. If you don´t know how to do that, use this [online tool](https://misode.github.io/pack-mcmeta). The pack format should be 15 for 1.20.1
* Create a new folder named `data` containing another new folder also named like your Style Pack
* Inside that innermost folder, create three new folders: `structures`, `loot_tables` and `worldgen`
* Inside the `worldgen` folder, create a folder named `city_template_pool`

## 2. Infrastructural base plan
Decide what each building/structure type should represent in your Style Pack. Houses will probably always represent some kind of house, but structures intended to generate paths, streets, train routes and stations can be used for different purposes. To get an idea of how streets, train routes, stations etc. are distributed throughout the city, have a look at the [City Structure](https://github.com/Quatryl23/Mesophils-Cities/wiki/City-Structure) page or load a Mesophil´s Cities world without any Style Pack installed.

## 3. Choosing mods _(optional)_
Decide if you want your Style Pack´s structures to contain modded blocks, and what Mods are required for that. Note that the more Mods you include, the more Mods need to be loaded when using your Style Pack. For complex modded blocks, you might have to [check](https://github.com/Quatryl23/Mesophils-Cities/wiki/Overview:-Style-Pack-Creation#can-i-use-modded-blocks) if they work normally in world generation.

Additionally, you can use mods to help you building. Mods like [WorldEdit](https://www.curseforge.com/minecraft/mc-mods/worldedit) or [Effortless Building](https://www.curseforge.com/minecraft/mc-mods/effortless-building) can help you build faster and are NOT required to play the Style Pack when you use them for building

## 4. Adding streets
* Start the Minecraft instance containing the [Style Pack Builder World](https://www.curseforge.com/minecraft/worlds/mesophils-cities-builder-world) and your chosen Mods.
* Enter the **Style Pack Building** world. The spawn should look like this:
![World Spawn](https://github.com/user-attachments/assets/200ca253-8846-4b25-a5a8-453e0788a277)
* You can ignore the chest and the pedestal for now, just read the signs on the first two wool columns
* Next, follow the quartz highway until you reach the first plot with yellow concrete
* These four build plots are made for the basic street structures:
![Street Plots](https://github.com/user-attachments/assets/e7d32b4a-066d-4d10-a357-a8f031b6d046)
* Build your streets on these plots. Make sure that the streets connect correctly to any other street at the yellow sides
* [Find out](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Determining-Ground-Level) at what height the structures have to generate for the ground level to be 63.
* Save the streets using the structure blocks. If you consider building mutliple street structures for variation, add something like `_1` to the structure name
* Move the saved nbt files from `saves/Style Pack Building/generated` in your Minecraft instance folder to the `structures` folder of your Style Pack. I´d recommend putting them in a new folder called `street` inside the `structures` folder
* Open the `worldgen/city_template_pool/street` folder in your Style Pack and create four [Street Template Pools](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-City-Template-Pool#templates) in there which reference the structures you just put into the `structures` or `structures/street` folder and use the previously determined height. [Structure Processors](https://minecraft.wiki/w/Processor_list) like [these](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Structure-Processors) can be useful.
* If named correctly, these files are automatically recognized when loaded and replace the default street structures with your new ones

## 5. Setting up a test world
* Create a new world in the same Minecraft instance: Game mode Creative, cheats on and World Type: Default.
* Move your Style Pack to the `datapacks` folder of your new world
* Execute `/datapack enable "file/[STYLE PACK NAME]"`. If the command returns `Unknown data pack 'file/[STYLE PACK NAME]'`, check if your datapack was found using `/datapack list`. If the printed list doesn´t contain your datapack, check that your datapack is located in the correct folder
* Execute `/city enter` to enter the City dimension
* Check if your streets generate instead of the default street structures. If they don´t, check the log for the [loading message](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Log-Messages) to see if the City template pools have been loaded correctly. If not, your Style Pack was probably not loaded
* Check if the height of the streets is correct. When walking on the sidewalk, your Y coordinate should be `64.00000`. If needed, correct them in the datapack. Make sure to edit the files of your Style Pack that is located in your world´s `datapacks` folder and not in any copy. Then execute `/reload` and move a few hundred blocks or `/tp @s ~1000 ~ ~` where the old world generation should transition into the corrected one.
* You can practically keep the test world open while you edit the style pack and just `/reload` + move whenever you want to test sth.

## 6. Adding train routes
* Next to the build plots for the streets you can find build plots for the train routes, marked with Blue Concrete and build plots with both colors. Build rails and streets on these so that all yellow sides connect to form streets and all blue sides connect to form train routes. Train routes should also have some form of sidewalk along the red concrete sides to make houses that generate next to it accessible
* Again, determine the correct height for the structures and save the structures using the structure blocks
* Move the structures into the `structures` folder of your Style Pack, preferably the train-only structures into a subfolder called `train`, the level crossing into the `street` subfolder and the bridge pieces into their own `bridge` subfolder (in `structures` or `structures/street`)
* Create [City Template Pools](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-City-Template-Pool#templates) for all new structures. For the bridge, you have to create a template pool for each of the pieces and [a special one for the whole bridge](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Multi%E2%80%90Part-City-Template-Pool) referencing these pools
* Test the new structures in the test world, correcting potential inaccuracies

## 7. Adding the train station
* As you might have already noticed, there is a giant build plot next to the train structures. This plot is meant for the biggest structure in the city which is the train station. Generating exactly twice in each 1920x1920 blocks square and always connected to at least two of its kind via train routes, it was developed as a long-distance transport hub like a train station with a size of 15x9 chunks (5x3 pieces). On the 5-piece-sides, it is centrally connected to a train route while the other sides are bordered by streets
* Build your train station / train station replacement, considering how the space is limited by adjacent streets (Maybe enter the debug world to have a picture in your mind)
* Save the structures, move them to your preferred position inside the `structures` folder and determine the ground height.
* Create [City Template Pools](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-City-Template-Pool#templates) for all the parts preferably saved inside the `special` folder and named after the part `station_1_[xy]`, with `[xy]` being the relative position of the part in the whole structure.
* Create one [special pool for the whole station](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Multi%E2%80%90Part-City-Template-Pool) containing the resource locations of the parts´ template pools

## 8. Adding footpaths
* For the footpaths, fly all the way to the first build plot next to the spawn platform and build your 4x4 path piece there. Since the path generation just places these small pieces in enormous amounts to form paths, the best design is probably just a solid square of ground blocks of your choice (maybe a rare, alternative piece with decoration as well)
* Save the structure, move it to a location inside the `structures` folder and create a [City Template Pool](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-City-Template-Pool#templates) for it

## 9. Adding the first houses
* After adding all the necessary infrastructure for the city, you can start with the main component, the houses. I´d recommend adding a few houses first before thinking about details that can make the houses more diverse and interesting to explore. To add your first houses:
* Choose any of the remaining build plots in the builder world that have no colored outline. Your long-term goal is to fill all of these plots with buildings. 
* Once you´ve chosen the plot, build the house. One key rule is that the houses will always border a street/path/train route on the north side (the side facing the quartz highway in the builder world). Every other side can border a street/path/train route as well but also other houses. Thus, if you build windows on these sides, consider using the [Optional Window Block](https://github.com/Quatryl23/Mesophils-Cities/wiki/Optional-Window-Block) for clean transitions in house placement.
* Save your house structure, move it to `structures/house` and create a [City Template Pool](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-City-Template-Pool).
* Repeat this for a few houses until you get used to building houses. Then continue with the following steps. Note that adding loot or house variations is not required for a complete style pack but can make your houses more detailed and thus more fun to explore. Another option is to first focus on completing the build process for all houses and then thinking about loot and house variation. In that case, skip steps 10 and 11 and continue with 12 first.

## 10. Adding loot _(optional)_
* Loot can be a good addition to houses to make exploration more rewarding. You don´t need to use chests for loot, many other container blocks also support loot tables
* Create [loot tables](https://minecraft.wiki/w/Loot_table), for example using [https://misode.github.io/loot-table](https://misode.github.io/loot-table)
* Place these loot tables in the `loot_tables` folder of your Style Pack
* Append them to your built structures´ containers by executing `/data modify block [blockpos] LootTable append [loottableID]`. Alternatively, you can use the Loot Table Wand item.
* If you restructure your Style Pack´s loot table folder, you need to re-append the loot tables to the container blocks. Thus, it is recommended to think of a persistent structure before appending any loot tables

## 11. Adding house variation _(optional)_
* There are two main approaches to house variation. You can use one or the other or combine them:
### 11.1 Structure Processors
* This easier way of house variation involves [Structure Processors](https://minecraft.wiki/w/Processor_list). The structure is processed on placement and can be modified allowing for variety
* You can use vanilla processors to apply simple changes
* Nearly the whole appearance of a house can be changed using [Block Variation Processors](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Block-Variation-Processor)
* Put the processor list files inside the `worldgen/processor_list` folder and add them to the corresponding [City Template Pool](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-City-Template-Pool)
### 11.2 Jigsaw generation
* This way of house variation uses [Jigsaw Blocks](https://minecraft.wiki/w/Jigsaw_Block) to generate smaller parts of a building randomly from a pool of built alternatives, e.g. single rooms or apartments in a big house
* Jigsaw variation can be especially helpful for big, monotonuos houses containing multiple rooms or apartments of the exact same shape and size. For these, you can build the inner parts seperately and then distribute them randomly throughout the structure
* To get started with Jigsaw variation, follow [these instructions](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Jigsaw-Variation)

## 12. Adding remaining houses
* Add all missing house structures. Remember that the generation frequencies of the different house sizes differ drastically, so the most special houses should not be build on a plot responsible for >2% of all generated houses
* Don´t forget to add the [Portal Houses](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Portal-Houses) as well

# 🏁 Your Style Pack is now complete 🏁
You can now use your Style Pack when playing Mesophil´s Cities. You can release that Style Pack on Modrinth or Curseforge as Data Pack or wrapped as a Mod. Remember to add all required dependencies including Mesophil´s Cities. We are very excited to see and try your Style Packs. When you release your Style Pack, feel free to contact us and we might feature your Style Pack through links on the Mod page or ingame.
If you still feel like expanding the pack, you can update the pack by:
- Adding more house variations (especially for common house sizes)
- Making the streets, bridges or train routes more detailed (e.g. using [Jigsaw Variation](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Jigsaw-Variation))
- Adding train station variants
- Implementing loot (if not already done, see 10) or improving the loot implementation in the city
- Implementing variation processors (if not already done, see 11.1) or adding more variations and variants
- Adding variation for houses using the Jigsaw system (if not already done, see 11.2)
- Requesting a feature for Style Pack creation that would make your Style Pack better (feel free to ask)
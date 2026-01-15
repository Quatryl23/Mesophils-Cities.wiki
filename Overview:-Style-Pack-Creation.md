## Step-by-Step Tutorial
[https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Pack-Creation-Tutorial](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Pack-Creation-Tutorial)

## FAQ

### What are Style Packs?
Style packs are used to provide structures and other configurations of city generation. They are datapacks that contain json files that are recognized by the Mesophil´s Cities mod and added to the pool of structures that can generate in the city. Therefore, multiple Style Packs can even be combined to generate a city containing randomly mixed structures of both packs (_was not tested though because there is currently only one Style Pack_).

### What knowledge is required to create your own Style Pack?
There are a few things that are helpful to know, but not hard to learn by doing. These include:
- Json File Syntax: [https://minecraft.wiki/w/JSON](https://minecraft.wiki/w/JSON)
- Structure Block Usage: [https://minecraft.wiki/w/Structure_Block](https://minecraft.wiki/w/Structure_Block)
- Minecraft Data Pack Structure: [https://minecraft.wiki/w/Data_pack](https://minecraft.wiki/w/Data_pack)

### How much work will the creation of a Style Pack be?
This depends on preference: If you want to make a complete Style Pack containing all structures that can spawn in the city dimension, you will need to build at least ~50 structures, including a big train station with a size of 240x144 blocks and, if you want custom loot, some loot tables as well. However, Style packs also function with just one structure to expand other Styles. A general rule: The more variety your Style Pack should have, the more work you´ll need to put into it.

### Can I use modded blocks?
Yes, most modded blocks should work fine in the city. There might be some complex blocks that mess with World Generation and Rotation to be specific, so I´d recommend testing how these blocks behave when rotated by making a test structure and place that structure in different rotations using `/place template <your_pack:your_template> <clockwise_90/counterclockwise_90/180>` ([https://minecraft.wiki/w/Commands/place](https://minecraft.wiki/w/Commands/place)). Feel free to ask if you have questions about compatibility with specific mods. There are certain mods with this issue that Mesophil´s Cities contains utilities to use blocks that normally fail rotation, currently Create (chosen blocks) and Mr Crayfish´s Refurbished Furniture mod (chosen blocks). 
Mods whose blocks are contained inside your pack´s structures obviously are a dependency of your Style Pack.

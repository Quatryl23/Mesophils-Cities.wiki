_For the Jigsaw Variation, "outer structure" or "parent structure" refers to the structure which is generated through a City Template Pool and causes the generation of the smaller structure (template), referred to as "Jigsaw template"_

To implement Jigsaw variation in your structures, you have to:

1. Decide which part of the structure should be randomly generated using Jigsaw blocks. The part has to be inside of the structure bounds and all alternative Jigsaw templates should have that exact size (most of the time)

2. Add a jigsaw block to the outer structure bordering a block that is inside the Jigsaw template area. The Jigsaw block must face the side bordering the Jigsaw template area (the side showing an actual jigsaw piece).

3. Build the Jigsaw templates. (if in the Mesophil´s Cities Builder World, you could do that north of the quartz highway.)

4. Add a Jigsaw block to every Jigsaw template, placed so it borders the previously placed Jigsaw block in the parent structure. The jigsaw block should also be facing that way. If you had to replace other blocks with a Jigsaw block, put the replaced block´s id in the `turns_into` field of that Jigsaw block.

5. Choose any name (like `minecraft:apartment`) and put that name in the `Target Name` field of the Jigsaw Block in the outer structure and the `Name` field of the other Jigsaw blocks

6. Save your Jigsaw Templates using Structure Blocks and put them inside the `structures` folder of your Style Pack. It can be practical to create a sub-folder for all jigsaw templates called `jigsaw` or `room`

7. Create a [Jigsaw City Template Pool](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-Jigsaw-City-Template-Pool) json file that specifies the generation rules of the built Jigsaw templates. Reference that pool in the `Target Pool` field of the outer structure´s Jigsaw Block. Note that the folder `/data/worldgen/city_template_pool/jigsaw` is automatically appended, so a pool in `yourpack:data/worldgen/city_template_pool/jigsaw/houses/house1/rooftops.json` would be referenced as `yourpack:houses/house1/rooftops.json`
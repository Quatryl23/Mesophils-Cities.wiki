[City Template Pools](https://github.com/Quatryl23/Mesophils-Cities/wiki/Style-Packs:-City-Template-Pool) require generation height to be specified. You can determine that height by looking at a structure from the side:

![Example](https://github.com/user-attachments/assets/8027531d-4c12-4632-b66d-089ed5b4dd37)
The highest block of the ground is always at height 63.  
In the example above, the highest block of the ground is two blocks above the lowest, so the generation must be the height of the lowest block, 61.  

The ground height in the city should always be 63, so the generation height must be `64 - ground thickness in the structure`
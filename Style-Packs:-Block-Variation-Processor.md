`mesophils_cities:block_variation`

Structure processor that replaces all blocks of a specified type with a random block from a specified selection

# Syntax (In a `processor_list` file)
```
[{
    "processor_type": "mesophils_cities:block_variation",
    "variation_groups": [{
        "avoid_duplicates": true,
        "variations": [{
            "inputs": ["mod:block", "mod_block"] or #"mod:tag" or "mod:block",
            "outputs": ["mod:block", "mod_block"] or #"mod:tag" or "mod:block"
        }],
        "weights": [1, 3]
    }]
}]
```
`"processor_type": "mesophils_cities:block_variation"`: Always required

`variation_groups`: List of variation groups, required; Variation groups contain one or multiple variation rules that are applied simultaneously and thus use the same random mapping

`avoid_duplicates`: If true, all outputs will be assigned to an equal number of inputs, if possible. Optional, defaults to false

`variations`: List of input-output pairs (variations) that are applied analogically, required

`inputs`: Specifies a pool of blocks. Every block from that pool is assigned a block from the `outputs` pool at random that every instance of that block in the processed structure is replaced with. Can be a block, list of blocks or a block tag. The number of blocks in `inputs` must be the same for every variation in a variation group. Optional, a copy of `outputs` by default

`outputs`: Specifies a pool of blocks. Every block from the `inputs` pool is assigned a block from this pool at random that every instance of that block in the processed structure is replaced with. Can be a block, list of blocks or a block tag. The number of blocks in `outputs` must be the same for every variation in a variation group. Required

`weights`: Sets weights for the `outputs` of every variation in that variation group so that chosen blocks are more likely to be assigned to the `inputs` than other blocks. Must be a list of integers which length matches the number of blocks in `outputs`. Optional, all weights are 1 by default

# Examples
### Demo 1
```
[{
    "processor_type": "mesophils_cities:block_variation",
    "variation_groups": [{
        "variations": [
            {
                "outputs": "#demo:tag_1"
            }
        ]
    }]
}]
```
**Effect:** All blocks in `tag_1` of the `demo` mod are replaced with random blocks from `tag_1` of the `demo` mod

### Demo 2
```
[{
    "processor_type": "mesophils_cities:block_variation",
    "variation_groups": [{
        "variations": [
            {
                "inputs": "#demo:tag_0",
                "outputs": "#demo:tag_1"
            }
        ]
    }]
}]
```
**Effect:** All blocks in `tag_0` of the `demo` mod are replaced with random blocks from `tag_1` of the `demo` mod

### Demo 3
```
[{
    "processor_type": "mesophils_cities:block_variation",
    "variation_groups": [{
        "variations": [
            {
                "inputs": "demo:red_block_slab",
                "outputs": ["demo:green_block_slab", "demo:red_block_slab", "demo:blue_block_slab", "demo:yellow_block_slab"]
            },
            {
                "inputs": "demo:red_block",
                "outputs": ["demo:green_block", "demo:red_block", "demo:blue_block", "demo:yellow_block"]
            }
        ],
        "weights": [1, 4, 2, 1]
    }]
}]
```
**Effect:** The `red_block` and the `red_block_slab` of the `demo` mod are replaced with colored variants. The `red_block` and `red_block_slab` are in the same variation group, so their color still matches after the processor is applied. 50% of the time the color stays red, 25% blue, 12,5% green and 12,5% yellow.

### Demo 4
```
[{
    "processor_type": "mesophils_cities:block_variation",
    "variation_groups": [{
        "avoid_duplicates": true,
        "variations": [
            {
                "outputs": "#demo:wooden_planks"
            },
            {
                "outputs": "#demo:wooden_doors"
            },
            {
                "outputs": "#demo:wooden_logs"
            }
        ],
        "weights": [2, 2, 2, 1, 2, 3, 2, 4, 3, 1]
    }]
}]
```
**Effect:** Blocks in the `wooden_planks`, `wooden_doors` and `wooden_logs` tag of the `demo` mod are replaced with random blocks from their tag. If the wooden variants in the tags are ordered the same way, the wood types will still match after the processor is applied. The wood types also seem to have different probabilities of being used, but since no two inputs use the same output (`avoid_duplicates`), `weights` would actually have no effect.

### Demo 5
```
[{
    "processor_type": "mesophils_cities:block_variation",
    "variation_groups": [{
        "variations": [
            {
                "inputs": ["demo:red_bed", "demo:white_bed"],
                "outputs": "#demo:beds"
                
            }
        ],
        "weights": [3, 2, 1, 1, 2, 2, 1, 1, 1, 1, 1, 1, 1, 2, 4, 2]
    },{
        "avoid_duplicates": true,
        "variations": [
            {
                "inputs": ["demo:block_1", "demo:block_2", "demo:block_3", "demo:block_4"],
                "outputs": ["demo:block_1", "demo:block_2"]
            }
        ]
    }]
}]
```
**Effect:** This variation processor features two processes independently of each other (two different variation groups): The `red_bed` and `white_bed` are replaced with blocks from the `beds` tag (different weights) while two of `block_1`, `block_2`, `block_3` and `block_4` become `block_1` and the other two become `block_2`, due to `avoid_duplicates` being true.
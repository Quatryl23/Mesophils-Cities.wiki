`mesophils_cities:block_variation`

Structure processor that replaces all blocks of a specified type with a random block from a specified selection

# Syntax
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
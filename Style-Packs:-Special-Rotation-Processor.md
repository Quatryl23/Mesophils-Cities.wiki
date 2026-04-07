`mesophils_cities:special_rotation`

Structure processor that rotates certain blocks in structures manually that do not support worldgen rotation by themselves

# Syntax (in a `processor_list` file)
```
[{
    "processor_type": "mesophils_cities:special_rotation"
}]
```
**Has no parameters**

## Affected blocks

|  Mod |  Blocks | Effect |
|---|---|---|
| Mr. Crayfish's Furniture Mod: Refurbished | All electricity blocks | Node connections are correctly rotated |
| Mr. Crayfish's Furniture Mod: Refurbished | Electricity Generator | Generator is turned on and supplied with 25,600 - 16,384,000 ticks of energy |
| Create | Train Track | References to connected tracks and more are correctly rotated |
| Create | Train Signal | References to targeted track and more are correctly rotated |
| Create | Train Station | References to targeted track, door opening direction and more are correctly rotated |
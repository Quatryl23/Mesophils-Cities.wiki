![](https://github.com/user-attachments/assets/7894cc19-e54c-47ac-a3f7-60cb866756b8)

`mesophils_cities:temporary_glass`

* Technical block for Style Pack creation
* Only accessible through `/give @s mesophils_cities:temporary_glass`
* Used at the outer edge of structures to connect to neighbor structures cleanly
* When placed/generated in the City dimension, "activates" and gets replaced based on adjacent blocks

---

### Properties
* The block entity saves two possible blockstates it can turn into: `window` and `wall`
* Has two modes: window and fence. Fence mode is active as long as `wall` is not set
* In fence mode, the `window` blockstate resembles a fence instead of a window, which is placed if it doesn´t border a solid block (then, fence would be redundant)
* In window mode, the `window` blockstate resembles a window and the `wall` blockstate a wall. The window is placed if it is not obstructed by a wall on the OUTSIDE side, otherwise the wall is placed
* Has two directional properties: `facing` and `secondary_facing`. These properties store the directions to be checked on load. `secondary_facing` is only needed for Optional Window Blocks in the corners of buildings. If the `secondary_facing` is used (differs from `facing`), `is_corner` is true
* The block also has `fence_y_level` and `turns_into` properties which are used for more consistent (fence) replacement internally.

---

### Setup
* Can be setup in any dimension except for the City dimension
* Once placed down, renders as a Glass block with an "OUTSIDE" sign on one side (the `facing` side)
* The first time you right-click the block after placement with another block, the Optional Window Block should render as this block now, indicating that the `window` blockstate has been set
* The second time you right-click the block with another block, a miniature version of that block should be rendered centrally inside the Optional Window Block, indicating that its `wall` blockstate has been set
* Every additional right-click with blocks or items does not influence the Optional Window Block with set `window` and `wall` properties
* Interacting with an empty hand adds or removes the targeted side from the `facing` or `secondary_facing` values
* You can ctrl-middle-click a prepared Optional Window Block to copy over its properties and place it in large amounts

---

### Should I use this?
PROS:
* Seemless transition between house/house and house/street
* Prevents windows blocked by walls and windowless walls next to a street

CONS:
* Slight performance impact, should not be heavy compared to block entity ticking in a dense City dimension
* Can fail in some situations
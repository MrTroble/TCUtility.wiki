# Hitbox
The hitbox is a list of 6 integer values that specify the size of the hitbox in pixels. 16 pixels are 1 block.

It affects the following [block types](https://github.com/MrTroble/TCUtility/wiki/BlockTypes):
* "cube"
* "cube_rot"
* "cube_rot_all"
* "hanging"
* "garage"

The other block types are not affected by this.

# Layout
The layout is as shown here
```
[x1, y1, z1, x2, y2, z2]
```
The default orientation is north and is rotated automatically.

# Example
```
[4, 0, 16, 12, 16, 16]
```
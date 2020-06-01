### Schematic Set
A schematic set consists of a selector and optional modifiers.

![space](http://chojo.u.catgirlsare.sexy/yZsxd5nh.png)

#### Selector
The selector defines which schematics will be used. you can search for schematic with a name or regex. You can also select schematics inside a directory or use a saved preset.
The selector is always required and is the first argument to define a schematic set. It is followed by several optional modifiers of the schematics inside the schematic set.

##### Name
A name. This will use every schematic which exactly matches this name.
If you want a broader search you can add a * at the and. This will use every schematic which starts with the name.

`<name>@rotation!flip:weight`
+ `tree_*` - this will match all schematics which start with tree_ 
+ `tree_acacia_01` - This will match the schematic with the name 'tree_acacia_01'

##### Regex
 If you want it more specific you can use a regex too. A regex has to start with a `^`.

`^<regex>@rotation!flip:weight`
+ `^tree_.+?` - This will match all schematics that start with tree
+ `^tree_acacia_[0-9]{1,3}` - This will match all schematics that start with tree_acacia_ and have the number 1-999 at the end.
+ For further information I recommend this [site](https://www.regextester.com/)

##### Directory
If you are an organized human, you have all your schematics properly sorted in folder. You can select schematics inside a folder or all schematics inside a folder and its sub folders. To select all subfolders simply add a '*' at the end of the folder.

`$<directory>@rotation!flip:weight`
+ `$tree` - Uses all schematics inside the folder tree
+ `$tree*` - Uses all schematics inside the folder tree and it subfolders

##### Preset
Presets don't support modifiers. They load schematic sets, which already have modifiers.
A saved preset can be loaded with:
`&<preset>`

#### Modifier
The modifier are optional. The order doesn't matter.
The entered values will be applied before pasting the schematic.

Every modifier has some explicit values.
For for flip and rotation you can use a `*` for a random value.
These will change everytime the brush pastes a schematic.

##### Flip
You can flip a schematic on the North South Axis (N) or on the East West Axis (E). Probably all values are valid.
But they do all the same. So N is equals to S and NS and SN.
If the `*` is used the rotation will be None, N and E.

`!flip`

##### Rotation
The rotation can be 0 which is default, 90, 180 or 270.
If the `*` is used the rotation will be 0, 90, 180 or 270.

`@rotation`

##### Weight
The weight defines the chance that the brush is used if a schematic brush contains more than one brush.
If a brush doesn't has a weight the average of all weighted brushes will be used.

`:weight`

![space](http://chojo.u.catgirlsare.sexy/yZsxd5nh.png)

### Brush Flags
A brush can have several flags which change the behaviour of the brush and the placement of the schematics.
All flags have a short form.

#### Placement
A schematic can be placed in several method.
Before a schematic is placed, we modify the origin of the schematic.
The origin position is equal to the block you pointed at with the block.
The origin is always at the x and z center of your schematic, but we allow you to change the y value which is most important.

**Middle**: The origin will be in the y center of the schematic
**Bottom**: The origin will be on the lowest point of you schematic
**Drop**: The origin will be at the lowest non air block in your schematic. This is the default value.
**Top**: The origin will be on the highest point of you schematic
**Raise**: The origin will be at the highest non air block in your schematic

`-placement:type`
`-place:type`
`-p:type`

Hint you can also use only the first letter of the type. This means that: `-p:d` is equal to `-placement:drop`

#### YOffset
The y offset is applied after the placement changes. You can raise or lower a schematic before pasting.
This is useful for trees if you want be sure, that they will not be placed on top of gras.

`-yoffset:number`
`-yoff:number`
`-y:number`

#### Replaceall
On default the schematic brush only replaces air. We dont want to destroy existing structures.
This will change the behavioud. So we can replace blocks, which are solid.

`-replaceall`
`-repla`
`-r`

#### Placeair
On default we don't place air block. If you want to change this use this flag.

`-includeair`
`-incair`
`-a`

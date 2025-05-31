* Parameters:
  * `<card layer>` TABLE _Optional_:
    * `include` SEQUENCE of COORDs/RECTs
    * `exclude` SEQUENCE of COORDs/RECTs
    * `timing` SEQUENCE of INTEGERs
    * `is_periodic` BOOLEAN
    * `direction` SEQUENCE is `{STRING, STRING, STRING}`

# COORDs and RECTs
A COORD is a TABLE with keys `x` and `y`. These coordinates correspond to points/sprites on an atlas, hence they are 0-indexed.

A RECT is an extension of COORDs; it is a TABLE with keys `x1`, `x2`, `y1`, and `y2`, which correspond to the point/sprite corners of a rectangle on an atlas. RECTs are automatically evaluated by the Skim macro, so the only thing that needs to be inputted in `include` and `exclude` is a TABLE, not an Object.

A RECT a shorthand for a list of COORDs. For example, the RECT `{x1=2, x2=3, y1=4, y2=5}` is equivalent to the sequence of COORDs `{x=2,y=4}, {x=3, y=4}, {x=2, y=5}, {x=3, y=5}`.

[visualization wip]

# Direction
The direction SEQUENCE contains three STRINGs:
* The first corresponds to the _group type_. It accepts the values `row/r` or `col/c`, and throws an error for any other value. This determines whether the macro skims through the active area (see next section) row-wise or column-wise.
* The second corresponds to the _group iteration direction_. It accepts the values `forward/f` or `backward/b`, and throws an error for any other value. This determines the order in which rows/columns are iterated through.
* The third corresponds to the _group sub-iteration direction_. It accepts the values `forward/f` or `backward/b`, and throws an error for any other value. This determines the order in which the sprites in each row/columns are iterated through.

[visualization wip]

# Active area
The active area refers to the collection of sprites in the atlas that contribute to the animation of a layer. 

[wip]
* visualization of include and exclude for active area and iterating through it
In the card object (i.e. Joker), animations are defined with the `animation` property. The `animation` property can take one of two properties:
* `frames` TABLE
* `macro` TABLE

## `frames`
This property takes a TABLE with keys corresponding to the layers of a card (all optional); these layers are defined onto `G.cardanim.card_layers`. In Ascensio, these layers are `pos`, `soul_pos`, and `soul_pos_extra` (which corresponds to `soul_pos.extra`, implemented by the dependency Cryptid).

The values of `frames` are each <u><span title="TABLE with ordered integers">SEQUENCEs</span></u> of TABLEs of the form `{x=#,y=#,t=#}`, each of which will be referred to as a "frame":
* `x` and `y` are coordinates on an atlas.
* `t` OPTIONAL (default=1) is the duration of the frame; a frame persists for `t*0.1` seconds (that is, animations run at a rate of 10 fps, or 0.1 spf).

Each layer of `frames` do not need to have equal duration; they can "desynchronize" and assume separate cycles.

### Example
```lua
SMODS.Joker {
  ...
  animation = {
    frames = {
      pos = {
        { x=1, y=1, t=1},
        { x=2, y=1, t=1},
        { x=3, y=1, t=5},
        { x=1, y=2, t=1},
        { x=2, y=2, t=1},
        { x=3, y=2, t=5},
      },
      soul_pos = {
        { x=1, y=3, t=1},
        { x=2, y=3, t=1},
        { x=3, y=3, t=1},
      },
    },
  },
  ...
}
```

## `macro`
Alternatively, instead of manually writing out frame sequences, [macros](../wiki/Animation-macros) can be defined to automatically generate frame sequences via a function. The property `macro` must always take a property `type`, which is a STRING containing the name of the macro. Any further properties are dependent on the macro itself, but all go under `macro`.

Currently, Ascensio only has the macro "[skim](../wiki/Macro---Skim)".

### Example
```lua
SMODS.Joker {
  ...
  animation = {
    macro = {
      type = "skim",
      ...
    },
  },
  ...
}
```
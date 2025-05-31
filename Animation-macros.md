Macros are file-separated functions that automatically generate frame sequences. They are loaded via the main Cardanim file, after which cards can define an animation using a macro.

# Ascensio macros
Currently, Ascensio only has the macro "skim".

# Writing macros
Macros are added as properties of the object `G.cardanim.animation_macros`. Macros should be written so that when the file containing the macro is loaded (i.e. via `SMODS.load_file()`), the macro is added directly to the aforementioned object.

* The macro function takes a TABLE (usually named `macro_obj`), which is the same TABLE as `<card center>.animation.macro`.
* The return value should be a TABLE with the same format as `<card center>.animation.frames`.

It is recommended to specify default values for optional parameters, and throw errors with specific messages for non-optional/limited value parameters, for easier debugging.

To iterate through each card layer, `G.cardanim.card_layers` can be used.

## Example
```lua
G.cardanim.animation_macros.example_module(macro_obj)
  local example_variable = macro_obj.example_variable or 1
  ...
  return {pos = {
    { x=1, y=1, t=2},
    { x=2, y=1, t=4},
  }}
end
```
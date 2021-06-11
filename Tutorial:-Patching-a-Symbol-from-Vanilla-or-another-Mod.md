Arguably, one of LuckyAPI's most powerful features is to patch (modify) symbols that have already been loaded into the game, whether they are from the vanilla game or another mod. This is most useful to better integrate existing content with your own content. You can modify just about anything about symbols, ranging from their value and rarity to their name and description to their effects. Symbols can have an unlimited amount of patches applied to them.

In order to create a new Symbol Patch, you'll want to make a new folder in your mod folder named `symbol-patches`. In this folder, make a new `.gd` file, named after the symbol you are patching. For example, if you are patching the `king_midas` symbol, the file should be called `KingMidas.gd`. Add this boilerplate code to your file:
```gdscript
extends "res://modloader/SymbolPatcher.gd"

func init(modloader: Reference, params):
    self.modloader = modloader
    self.id = "<patching-symbol-id>"
```

Make sure to replace the `<patching-symbol-id>` with the symbol's internal ID. If you aren't sure what the internal ID is, you may want to consult the [Luck be a Landlord Wiki](https://luck-be-a-landlord.fandom.com/wiki/Symbols) to find the ID.

Remember to register your symbol patch in your `mod.gd`:
```gdscript
### mods/<mod-id>/mod.gd
extends Reference

# Called when the mod is loaded.
func load(modloader: Reference, mod_info, tree: SceneTree):
    
    # ...
    # Load a mod symbol from the file symbols/YourModSymbol.gd, and add it to the game.
    modloader.add_symbol_patch("res://<mod-id>/symbol-patches/YourSymbolPatch.gd")
    # ...
```

Right now, your symbol patch won't actually do anything. In order to modify an existing symbol, you have to add functions to your symbol patch file which modify the symbol's information. The information for this will be found below.

## Patching base Value
In order to patch the symbol's base value, include this code into your patch:
```gdscript
func patch_value(value):
    return value
```

Replace the returned `value` with your new symbol value. I recommend adding a number to the value rather than directly returning a new value, as this makes your patch more compatible with other patches. For example, if you wanted to increase a symbol's base value by 2 coins, you could add this function to your symbol patch:
```gdscript
func patch_value(value):
    return value + 2
```

## Patching symbol Values
This isn't too useful unless you are adding new behavior for your symbol. You can paste this code into your patch:
```gdscript
func patch_values(values, value_index):
    values.push_back(5)
    return values
```

Make sure to push any values you want into the values array. The `value_index` parameter is the current length of the values array. In order for your patches to be more robust, you should use `value_index` as a starting index when accessing symbol values in your patch. Example:
```gdscript
var value_index: int

# ...

func patch_values(values, value_index):
    self.value_index = value_index
    # This is the value we want to reference in our description and conditional effects.
    values.push_back(10)
    return values

func patch_description(description):
    # The value_index will contain the index of our first patched value, so you don't have to guess what that index is.
    # We add 1 to this value because the `values` tag in descriptions is indexed starting at 1. `values[0] == <value_1>`
    return join(description, "This symbol has the number <value_" + str(value_index + 1) + "> in its value array.")

func add_conditional_effects(symbol, adjacent):
    # This effect is randomly activated with a 10% chance, the 10 is drawn from the values array.
    symbol.add_effect(effect().if_value_random(value_index).animate("bounce"))
```

## Patching symbol Rarity
You can easily patch a symbol's rarity like so:
```gdscript
func patch_rarity(rarity):
    # Valid rarities are "common", "uncommon", "rare", "very_rare", and null
    return "common"
```

## Patching symbol Groups
Adding symbols to new groups is probably one of the most common uses for patching. This can be done like so:
```gdscript
func patch_groups(groups):
    groups.push_back("a_new_group")
    return groups
```

Remember to push every group you want to add the symbol to. You can also modify the groups array in other ways if you like.

## Patching symbol Texture
This mostly exists for modders who want to make "texture packs" for the game. You can change the symbol's texture like so:
```gdscript
func patch_texture(texture):
    return load_texture("res://<your-mod-id>/path/to/your/texture.png")
```

## Patching symbol Name
I don't expect this to be used much, but it still exists. You can change the symbol's name like so:
```gdscript
func patch_name(name):
    return "The New Symbol Name"
```

## Patching symbol Description
If you are modifying the symbol's effects (which is explained later on), you will also want to patch the description with information on these new effects. I highly recommend keeping the `join` in your code. It automatically handles joining a string to another string with a space in between, taking into consideration the lengths of the strings. Use this code:

```gdscript
func patch_description(description):
    return join(description, "This symbol also does something else cool!")
```

## Adding new effects
If you've read the tutorial on [Adding a new Mod Symbol](https://github.com/ValgoBoi/LuckyAPI/wiki/Tutorial:-Adding-a-new-Mod-Symbol), the effects system works the same here. Essentially, you're just adding new effects on top of the already-existing ones. If you aren't sure what effects are, go give that tutorial a read.
```gdscript
func add_conditional_effects(symbol, adjacent):
    symbol.add_effect(<some_effect>)
```

## Updating the corner text
Again, the corner text is explained in the tutorial on [Adding a new Mod Symbol](https://github.com/ValgoBoi/LuckyAPI/wiki/Tutorial:-Adding-a-new-Mod-Symbol). Go read that if you don't know what the corner text is. You can override a symbol's corner text like this:
```gdscript
func update_value_text(symbol, values):
    symbol.value_text = symbol.permanent_bonus
    symbol.value_text_color = "<color_FBF236>"
```

## Controlling whether a symbol can be found
For finer control over whether a symbol can be found, you must override the `can_find_symbol` function. This function should return true when a symbol should be findable, and false when it shouldn't be findable. For example, in order to make a symbol behave like the `highlander`, which can only be found if there are no highlanders in your inventory already, you can use this code:
```gdscript
func can_find_symbol(symbol_grid):
   # This call to count_symbols counts the amount of symbols with id "highlander_clone". If there are 0 of these symbols, we return true, allowing for our highlander clone to be found. Otherwise, we return false, preventing it from being found.
   return count_symbols("inventory", { "type": "highlander_clone" }) == 0
```

You can put just about any condition you like in `can_find_symbol`, which can make for some interesting gameplay.

## Using parameters to remove redundant patches
Say you are a mod developer that is updating sprites to vanilla symbols. From the information we've seen so far, you can definitely do that, but it would require a lot of copy and pasting. Mod Symbols and Symbol Patches include a feature called parameters, which allows similar patches to be done with a single patch file.

When you call the `modloader.add_symbol_patch()`, the 2nd parameter actually specifies the parameters to the symbol patch, which get passed in as the `params` argument in the patch's `init` function. This allows a single patch to do different things depending on the information passed in. This technique can also be used for Mod Symbols, but it is arguably much more useful on patches.

To do the texture patching from earlier, you can use this patch:
```gdscript
extends "res://modloader/SymbolPatcher.gd"

var texture_path := null
func init(modloader: Reference, params):
    self.modloader = modloader
    self.id = params.id
    self.texture_path = params.texture_path

func patch_texture(texture):
    return load_texture(self.texture_path)
```

Then, in your `mod.gd`, you can do:
```gdscript
modloader.add_symbol_patch("res://mod-id/path/to/your/patch.gd", {"id": "a_symbol_id", "texture_path": "res://mod-id/path/to/your/texture.png"})
```

That should be everything you need to know to patch vanilla symbols to your heart's content! Remember, if you ever need help with making mods, feel free to join [our Discord Server](https://discord.gg/7ZncdvbXp7) and ask for help!
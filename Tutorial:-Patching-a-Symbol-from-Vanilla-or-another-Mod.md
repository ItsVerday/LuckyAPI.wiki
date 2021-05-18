Arguably, one of LuckyAPI's most powerful features is to patch (modify) symbols that have already been loaded into the game, whether they are from the vanilla game or another mod. This is most useful to better integrate existing content with your own content. You can modify just about anything about symbols, ranging from their value and rarity to their name and description to their effects.

In order to create a new Symbol Patch, you'll want to make a new folder in your mod folder named `symbol-patches`. In this folder, make a new `.gd` file, named after the symbol you are patching. For example, if you are patching the `king_midas` symbol, the file should be called `KingMidas.gd`. Add this boilerplate code to your file:
```gdscript
extends "res://modloader/SymbolPatcher.gd"

func init(modloader: Reference, params):
    self.modloader = modloader
    self.id = "<patching-symbol-id>"
```

Make sure to replace the `<patching-symbol-id>` with the symbol's internal ID. If you aren't sure what the internal ID is, you may want to consult the [Luck be a Landlord Wiki](https://luck-be-a-landlord.fandom.com/wiki/Symbols) to find the ID.

Right now, your symbol patch won't actually do anything. In order to modify an existing symbol, you have to add functions to your symbol patch file which modify the symbol's information.
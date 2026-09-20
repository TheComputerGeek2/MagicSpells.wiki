[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/command/ItemSerializeSpell.java)

```yml
spell-class: ".command.ItemSerializeSpell"
```



# Description:

Spell serialises the handheld item into different supported [ItemStack object formats](Magic-Item-Config#formats) and saves it in YAML format as a magic item in `./plugins/MagicSpells/items/` (MagicSpells does not load these items, you have to move them to a spell file or `general.yml` just like any other [[Magic Items]]).



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `serializer-key` | Can be [`external::spigot`](https://www.spigotmc.org/wiki/itemstack-serialization/). **Since 4.0 Beta 14** it can also be [`external::vanilla`](https://minecraft.wiki/w/Argument_types#item_stack). | String | `"external::spigot"` |
| `indentation` | This is the indentation the ItemStack YAML object will generate. | Integer | `4` |



# Example:

```yml
item-serialise:
    spell-class: ".command.ItemSerializeSpell"
    indentation: 2
    serializer-key: external::vanilla
    str-cast-self: "Item serialised."
```

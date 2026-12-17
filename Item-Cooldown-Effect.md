[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/ItemCooldownEffect.java)

```yml
effect: itemcooldown
```



# Description:

Displays the vanilla item cooldown (like the Ender Pearl cooldown).



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `duration` | In server ticks. | Integer | `20` |
| `key` | **Since 4.0 Beta 19.** Namespaced key referring to all items with the "cooldown group" of the same key found under its `use_cooldown` item component. This option takes precedence over `item`. | [Namespaced Key](https://minecraft.wiki/w/Resource_location) |  |
| `item` | The cooldown applies to all items of the specified material. | [Material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html) | `"stone"` |

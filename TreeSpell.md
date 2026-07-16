[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/TreeSpell.java)

```yml
spell-class: ".targeted.TreeSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# [Spell Effect Positions](Spell-Effects#effect-positions):

* `special` - Plays the effect at every block placed during the tree growth animation.



# Description:

A targeted spell that makes a tree grow at the [targeted location](Spell-Configuration#block-target).



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `tree-type` |  | [Type of the tree](https://jasperlorelai.eu/paperdocs/-/org/bukkit/TreeType.html) | `tree` |
| `animation-speed` | Speed of the tree grow animation. | Integer | `20` |



# Example:

```yml
growtree:
    spell-class: ".targeted.TreeSpell"
    tree-type: redwood
```

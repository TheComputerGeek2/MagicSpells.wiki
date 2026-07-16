[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/TransmuteSpell.java)

```yml
spell-class: ".targeted.TransmuteSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that sets the [targeted block](Spell-Configuration#block-target) to another material.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `transmute-type` | [Block](Other-Data-Types#block-data) to change to. | String | `"gold_block"` | `true` |
| `transmutable-types` | List of [blocks](Other-Data-Types#block-data) which this spell can target. | String | `["iron_block"]` | `false` |



# Example:

```yml
transmute:
    spell-class: ".targeted.TransmuteSpell"
    transmutable-types:
        - GRASS_BLOCK
    transmute-type: GOLD_BLOCK
```

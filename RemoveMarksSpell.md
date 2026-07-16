[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/RemoveMarksSpell.java)

```yml
spell-class: ".targeted.RemoveMarksSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that removes marks near a targeted location.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `radius` | Radius of the spell. | Float | `10` | `true` |
| `power-affects-radius` | **Since 4.0 Beta 13.** | Boolean | `true` | `true` |
| `point-blank` | When `true`, the spell will be cast on the caster's location. When `false`, the spell will be cast on the [targeted block](Spell-Configuration#block-target). | Boolean | `false` | `true` |
| `mark-spell` | Internal name of the mark spell. | String |  | `false` |



# Example:

```yml
RemoveMarks:
    spell-class: ".targeted.RemoveMarksSpell"
    radius: 20
    power-affects-radius: false 
    point-blank: true 
    mark-spell: Mark
    str-cast-self: You have removed your mark. 
```

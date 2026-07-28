[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/BlinkSpell.java)

```yml
spell-class: ".targeted.BlinkSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

Teleports the caster to the [targeted block](Spell-Configuration#block-target).
- If the bottom side of the block is targeted, `pass-through-ceiling` controls whether the caster is teleported above or below the ceiling. The two blocks above have to be passable to check if the caster fits in the space.
- Otherwise, the spell will first check above the target block and then on the targeted side to see if the caster fits in the two blocks.



# Configuration:

* **Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.
* [General spell range options](Spell-Configuration#targeting-options) control how far the caster can blink.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `str-cant-blink` | If the Blink fails, it will send this message. | [Rich Text](Expression#rich-text) | `"You can't blink there."` |
| `pass-through-ceiling` | Defines whether or not to pass through ceilings if the bottom side of the block is targeted. If `false`, the caster will teleport below the ceiling instead. | Boolean | `false` |



# Example:

```yml
blink:
    spell-class: ".targeted.BlinkSpell"
    range: 20
```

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



# Configuration:

* **Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.
* [General spell range options](Spell-Configuration#targeting-options) control how far the caster can blink.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `str-cant-blink` | If the blink fails it will send this message. | [Rich Text](Expression#rich-text) | `"You can't blink there."` |
| `pass-through-ceiling` | Defines whether or not to pass through ceilings or not. | Boolean | `false` |



# Example:

```yml
blink:
    spell-class: ".targeted.BlinkSpell"
    range: 20
```

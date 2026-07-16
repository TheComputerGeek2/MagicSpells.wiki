[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/VinesSpell.java)

```yml
spell-class: ".targeted.VinesSpell"
```



# Description:

A targeted spell that makes vines grow on the [targeted block](Spell-Configuration#block-target).


# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `up` | Defines how far to spread the vines up. | Integer | `3` |
| `down` | Defines how far to spread the vines down. | Integer | `1` |
| `width` | Defines how far to spread the vines horizontally. | Integer | `1` |
| `animate-interval` | Interval between spawning vines. | Integer | `0` |



# Example:

```yml
vines:
    spell-class: ".targeted.VinesSpell"
    up: 3
    down: 3
    width: 0
    animate-interval: 5
```

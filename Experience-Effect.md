[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/FireworksEffect.java)

```yml
effect: experience
```

> [!IMPORTANT]
> Introduced in 4.0 Beta 19.



# Description:

Fake the change in experience level and/or progress for the player target of the effect.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `level` |  | Integer |  |
| `progress` | `[0, 100]` | Integer |  |
| `reset` |  | Boolean | `false` |



# Example:

```yml
effects:
  - position: caster
    effect: experience
```

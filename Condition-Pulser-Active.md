[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/PulserActiveCondition.java)

[Modifier](Modifiers) condition: `pulseractive`

> [!WARNING]
> **Since 4.0 Beta 14.**



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Checks how many pulsers the target has.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `pulser` - [`PulserSpell`](PulserSpell) internal name
- `operator` - Optional [operator](Modifiers#operator)
- `value` - Optional integer value
```yml
- pulseractive (pulser)(operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

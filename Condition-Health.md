[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/HealthCondition.java)

[Modifier](Modifiers) condition: `health`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Checks the entity's health.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `operator` - [Operator](Modifiers#operator)
- `value` - Integer - End with `%` if you want to express the value as a percentage.
```yml
- health (operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

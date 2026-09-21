[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/VariableCondition.java)

[Modifier](Modifiers) condition: `variable`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` (checks caster's `modifiers`) |



# Description:

Checks the player's variable.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `varName` - [Variable](Variables) name
- `operator` - [Operator](Modifiers#operator)
- `value` - Double value or [variable](Variables) name
```yml
- variable (varName)(operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

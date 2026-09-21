[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/LightLevelCondition.java)

[Modifier](Modifiers) condition: `lightlevel`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` |



# Description:

Checks the entity's light level.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `lightType` - May only be used **since 4.0 Beta 13**, and its valid values are: `block`, `sky`, or `any` (default if omitted).
- `operator` - [Operator](Modifiers#operator)
- `value` - Integer
```yml
- lightlevel (lightType)(operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/CustomNameCondition.java)

[Modifier](Modifiers) condition: `customname`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the entity's custom name is equal to the one specified. This does not work with players.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `name` - Spaces must be replaced by `__`. Supports [string expressions](Expression#string)
```yml
- customname (name) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

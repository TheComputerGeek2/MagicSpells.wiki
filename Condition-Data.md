[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/DataCondition.java)

[Modifier](Modifiers) condition: `data`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` (checks caster's `modifiers`) |



# Description:

Compares the specified [data element](DataSpell).


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `data element` - `__` can be used to substitute for spaces in the value. Supports [string expressions](Expression#string).
```yml
- data (data element) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

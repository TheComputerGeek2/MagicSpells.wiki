[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/TargetingCondition.java)

[Modifier](Modifiers) condition: `targeting`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the spell is targeting an entity type that matches at least one element.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `type` - Optional `caster` or an [entity type](Registry#entity-type)
```yml
- targeting (type 1),... [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

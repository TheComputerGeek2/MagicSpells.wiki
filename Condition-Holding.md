[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/HoldingCondition.java)

[Modifier](Modifiers) condition: `holding`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the entity is holding the items specified.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `material` - [Material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html)
- `durability` - Integer - Can be omitted or can be `*` to match any.
- `name` - Spaces replaced with `__`
```yml
- holding (material 1):(durability 1)|(name 1),... [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/OffhandCondition.java)

[Modifier](Modifiers) condition: `offhand`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the entity is holding, in the offhand slot, the item specified.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `material` - [Material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html)
- `durability` - Integer or `*` for any
- `name` - Use `__` instead of spaces
```yml
- offhand (material 1):(duration 1)|(name 1),... [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

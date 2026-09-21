[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/WearingCondition.java)

[Modifier](Modifiers) condition: `wearing`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the player has any of the items specified in any wearable slots.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `material` - [Material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html)
- `durability` - Integer - Can be omitted or you can put `*`
- `name` - Spaces replaced with `__`
```yml
- wearing (material 1):(durability 1)|(name 1),... [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

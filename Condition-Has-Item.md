[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/HasItemCondition.java)

[Modifier](Modifiers) condition: `hasitem`

> [!WARNING]
> This condition [has been deprecated](Deprecations#modifier-condition-hasitem) **since 4.0 Beta 17**.



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` |



# Description:

Passes if the entity or location is holding the item specified.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `material` - [Material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html)
- `durability` - Integer - Can be omitted, or you can put `*` to ignore checks
- `name` - Spaces should be replaced with `__`
```yml
- hasitem (material):(durability)|(name) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

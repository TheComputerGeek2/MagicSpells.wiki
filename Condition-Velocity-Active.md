[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/VelocityActiveCondition.java)

[Modifier](Modifiers) condition: `velocityactive`

> [!WARNING]
> **Since 4.0 Beta 13.**



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the entity is in the air because its velocity was changed by the specified [`VelocitySpell`](VelocitySpell).


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `spell` - [`VelocitySpell`](VelocitySpell) internal name
```yml
- velocityactive (spell) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

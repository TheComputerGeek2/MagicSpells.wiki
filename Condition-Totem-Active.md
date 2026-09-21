[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/TotemActiveCondition.java)

[Modifier](Modifiers) condition: `totemactive`

> [!WARNING]
> **Since 4.0 Beta 14.**



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Checks how many totems the target has. Operator and value are optional.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `totem` - [`TotemSpell`](TotemSpell) internal name
- `operator` - Optional [operator](Modifiers#operator)
- `amount` - Optional integer amount
```yml
- totemactive (totem)(operator)(amount) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/UsingItemCondition.java)

[Modifier](Modifiers) condition: `usingitem`

> [!WARNING]
> **Since 4.0 Beta 17.**



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` (not needed) |



# Description:

Passes if the item specified is being actively "used" or consumed. If no item is specified, it passes for any item.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `item` - Optional [[Magic Item String]]
```yml
- usingitem (item) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/ChestContainsCondition.java)

[Modifier](Modifiers) condition: `chestcontains`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `false` (not needed) |
| Has Location Target | `false` (not needed) |



# Description:

Passes if the chest at the defined location contains the defined magic item.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `world,x,y,z,item` - `item` should be written using the [[Magic Item String]] format.
```yml
- chestcontains (world),(x),(y),(z),(item) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

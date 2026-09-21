[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/HasItemAmountCondition.java)

[Modifier](Modifiers) condition: `hasitemamount`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` (for [inventory blocks](https://jasperlorelai.eu/paperdocs/org.bukkit.block/org/bukkit/inventory/class-use/InventoryHolder.html)) |



# Description:

Checks the entity's or block's item quantity.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `operator` - [Operator](Modifiers#operator)
- `value` - Integer
- `magicItem` - [[Magic Item String]]
```yml
- hasitemamount (operator)(value);(magicItem) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

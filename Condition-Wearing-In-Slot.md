[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/WearingInSlotCondition.java)

[Modifier](Modifiers) condition: `wearinginslot`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the player has the item specified in the specific wearable slot.


## [String Format](Modifiers#string-format-condition) Options:


### Before 4.0 Beta 16:

Arguments:

- `slot`:
  - `helm` (`hat`, `head`)
  - `chest` (`tunic`)
  - `leg` (`pant`)
  - `boot` (`shoe`, `feet`)
- `material` - [Material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html)
```yml
- wearinginslot slot=material [modifier action]
```


### Since 4.0 Beta 16:

- `groups` - [Slot groups](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/EquipmentSlotGroup.html) (old ones are still supported) separated by `,` and optionally negated by the `!` prefix
- `items` - [Magic Items](Magic-Item-String) separated by `|`
```yml
- wearinginslot slotGroups=items [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

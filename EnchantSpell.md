[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/instant/EnchantSpell.java)

```yml
spell-class: ".instant.EnchantSpell"
```



#  Description:

This spell allows the caster to enchant an item with the provided enchantments.



# Configuration:

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `enchantments` | List of enchantment lines in the format: <code>[(enchantment)](Registry#enchantments) (level)</code>. | String List |  |
| `safe-enchants` | Whether to respect max levels and item types for an enchantment. **Since 4.0 Beta 13** this option supports dynamic values through [string](Expression#string) expressions. | Boolean | `true` |
| `require-supported-item` | **Since 4.0 Beta 19.** When disabled, this allows items which are normally not supported by an enchantment to be enchanted on the item. This will always pass for `book`. | Boolean | `true` |



# Example:

```yml
Holy_Sword:
    spell-class: ".instant.EnchantSpell"
    enchantments:
        - unbreaking 1
        - knockback 1
        - fire_aspect 1
```

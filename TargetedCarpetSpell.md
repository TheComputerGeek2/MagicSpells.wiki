[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/CarpetSpell.java)

```yml
spell-class: ".targeted.CarpetSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

Summon a block at the [targeted location](Spell-Configuration#block-target) which when stepped on will be restored and cast the spell on the target that stepped on it. It can be used to make spells like landmines. **Before 4.0 Beta 14** the caster of this spell will not be able to touch-trigger it, and the spell only supports player targets.


# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `block` | [Block material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html) the platform is made of. | String | `"white_carpet"` | `true` |
| `radius` | Radius of the platform (in blocks). | Integer | `1` | `true` |
| `duration` | Duration of the platform (int ticks). | Integer | `0` | `true` |
| `touch-check-interval` | Defines how often in server ticks it should check players touching the carpet. | Integer | `3` | `false` |
| `circle` | Defines whether the carpets should form a circle. | Boolean | `false` | `true` |
| `remove-on-touch` | Defines whether the carpets should disappear when someone touches it. | Boolean | `true` | `true` |
| `power-affects-radius` |  | Boolean | `true` | `true` |
| `spell-on-touch` | [Sub-spell](Spell-chaining#sub-spells) to cast when someone touches the carpet. | String | `""` | `false` |



# Example:

```yml
carpet:
    spell-class: ".targeted.CarpetSpell"
    range: 100
    block: white_carpet
    radius: 2
    duration: 200
    touch-check-interval: 20
    remove-on-touch: true
    circle: true
```

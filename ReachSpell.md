[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/buff/ReachSpell.java)

```yml
spell-class: ".buff.ReachSpell"
```



> [!IMPORTANT]
> **Since `1.20.5` and `4.0 Beta 15`** you can instead use the `block_interaction_range` and `entity_interaction_range` attributes (See [attribute meta variables](Meta-Variables#attribute-meta-variables)).



# Targeting:

This spell can only be cast by/on players.



# Description:

A buff spell that lets the player place and (instantly) destroy [targeted blocks](Spell-Configuration#block-target).



# Buff Uses:

Buff spell [Uses](Buff-Spell#uses) increment whenever the player right clicks or left clicks.



# Configuration:

* This spell uses [general range options](Spell-Configuration#targeting-options).
* **Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `consume-blocks` | Defines whether to use blocks in the player's inventory as a cost for placement. | Boolean | `true` | `true` |
| `drop-blocks` | Defines whether broken blocks should drop as items. | Boolean | `true` | `true` |
| `disallowed-break-blocks` | [Materials](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html) | String List |  | `false` |
| `disallowed-place-blocks` | [Materials](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html) | String List |  | `false` |



# Example:

```yml
reach:
    spell-class: ".buff.ReachSpell"
    description: Place and destroy blocks from far away.
    cast-item: stick
    cooldown: 120
    duration: 60
    range: 15
    consume-blocks: true
    drop-blocks: true
    disallowed-break-blocks:
        - air
        - bedrock
    disallowed-place-blocks:
        - air
        - bedrock
    cost:
        - mana 50
    str-cost: 50 mana
    str-cast-self: You gain the ability to manipulate the world around you.
    str-fade: You can no longer manipulate the world around you.
```

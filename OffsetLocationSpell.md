[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/OffsetLocationSpell.java)

```yml
spell-class: ".targeted.OffsetLocationSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that casts other targeted spells at an offset. If no entity is found as target, the spell will be cast at the [targeted block](Spell-Configuration#block-target). You can force a block to be targeted by using `can-target: arrow` (since non-living entities cannot be targeted).



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Supports expressions |
|:-------|:------------|:----:|:--------------------:|
| `relative-offset` | The offset to use relative to the player. | [Vector](Other-Data-Types#vector) | `true` |
| `absolute-offset` | A hard offset related to the player's coordinates, not where they're looking. | [Vector](Other-Data-Types#vector) | `true` |
| `spell` | [Sub-spell](Spell-chaining#sub-spells) to cast at an offset. | String | `false` |
| `yaw` | **Since 4.0 Beta 15.** | [Angle](Other-Data-Types#angle) | `~0` | `true` |
| `pitch` | **Since 4.0 Beta 15.** | [Angle](Other-Data-Types#angle) | `~0` | `true` |



# Example:

```yml
Meteor:
    spell-class: ".TargetedMultiSpell"
    require-entity-target: false
    spells:
        - OffsetLocation

OffsetLocation:
    spell-class: ".targeted.OffsetLocationSpell"
    relative-offset: 0,10,0
    spell: MaterializeMagma

MaterializeMagma:
    spell-class: ".targeted.MaterializeSpell"
    block-type: magma_block
    falling: true
    apply-physics: true
    play-break-effect: true
```

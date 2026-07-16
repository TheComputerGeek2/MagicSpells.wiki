[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/StructureSpell.java)

```yml
spell-class: ".targeted.StructureSpell"
```

> [!WARNING]
> Introduced in **4.0 Beta 14**.



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

Capable of placing Minecraft structures in the world. You can use built-in structures and structures from the world file.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `structure-key` |  | [Namespaced Key](https://minecraft.wiki/w/Resource_location) |  |
| `mirror` |  | [Mirror](https://jasperlorelai.eu/paperdocs/-/org/bukkit/block/structure/Mirror.html) | `0` |
| `rotation` |  | [StructureRotation](https://jasperlorelai.eu/paperdocs/-/org/bukkit/block/structure/StructureRotation.html) | `none` |
| `palette` | The palette index of the structure to use, starting at `0`, or `-1` to pick a random palette. | Integer | `0` |
| `integrity` | Determines how damaged the building should look by randomly skipping blocks to place. This value can range from 0 to 1. With 0 removing all blocks and 1 spawning the structure in pristine condition. | Float | `1` |
| `include-entities` |  | Boolean | `true` |
| `relative-offset` |  | [Vector](Other-Data-Types#vector) |  |
| `absolute-offset` |  | [Vector](Other-Data-Types#vector) |  |
| `point-blank` | When `true`, the spell will be cast on the caster's location. When `false`, the spell will be cast on the [targeted block](Spell-Configuration#block-target). | Boolean | `false` |

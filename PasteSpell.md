[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/PasteSpell.java)

```yml
spell-class: ".targeted.PasteSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

Targeted Spell that pastes a WorldEdit schematic at the target location. Create a `.schem` file with WorldEdit and put it into `MagicSpells/schematics` folder.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `schematic` | Name of the schematic file. | String | `"none"` | `false` |
| `y-offset` | Modifies the start height location. | Integer | `0` | `true` |
| `undo-delay` | Delay before removing the schematic. | Integer | `0` | `true` |
| `paste-air` | Should the schematic paste air? | Boolean | `false` | `true` |
| `paste-structure-void` | **Since 4.0 Beta 19.** Should the schematic paste `structure_void`? | Boolean | `true` | `true` |
| `remove-paste` | Should the schematic be removed on server stop/reload? | Boolean | `true` | `true` |
| `paste-at-caster` | When `false`, the spell will paste the schemnatic at a [targeted block](Spell-Configuration#block-target). | Boolean | `false` | `true` |
| `prevent-overwrite` | **Since 4.0 Beta 19.** When unspecified or empty, all blocks are overwritten like usual. When `true`, after filtering out `paste-air` & `paste-structure-void`, this option will prevent the paste from succeeding if a schematic block overrides any block in the world. When a Predicate, it only prevents overwriting of blocks that match the predicate. For example, you can allow the replacement of blocks that have the [`#replaceable`](https://minecraft.wiki/w/Block_tag_(Java_Edition)#replaceable) tag (plants, liquids, water, etc. - **but also `light` blocks**). But you can easily prevent extra blocks with the predicate, like `light`, `barrier`, `bedrock`, etc.</br></br>For example: `"!#replaceable && (light && bedrock && barrier)"` | `true` (for all blocks) or [Predicate](Other-Data-Types#predicate) of [Material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html) (exclusively block types) | `false` |
| `transformations` | **Since 4.0 Beta 19.** Section list of ordered [affine transformations](https://en.wikipedia.org/wiki/Affine_transformation) applied to the clipboard before pasting. | [Transformation](#transformation) section list |  | `true` |


## Transformation:

Each transformation list element can have a `type`, and type-specific options:
- `translate` - has `translaton` ([Vector](Other-Data-Types#vector))
- `rotate` - has `axis` (String, can be `x`, `y`, or `z`) and `angle` (Double)
- `inverse`

Example:
```yml
transformations:
  - type: translate
    translation: 1,0,0

  - type: rotate
    axis: x
    angle: 90

  - type: inverse
```



# Example:

```yml
paste:
    spell-class: ".targeted.PasteSpell"
    schematic: schematicName.schem
    y-offset: 1
    undo-delay: 100
    paste-air: false
    remove-paste: true
    paste-at-caster: false
```

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ParticleCloudSpell.java)

```yml
spell-class: ".targeted.ParticleCloudSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

Targeted Spell that creates a particle cloud at the target location, applying potion effects.



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:------:|:------------|:----:|:-------:|:--------------------:|
| `custom-name` | Name that displays above the cloud. | [Rich Text](Expression#rich-text) |  | `true` |
| `particle-name`<br><br>**Between 4.0 Beta 13-16** you had to use `particle` due to an accidental rename. | [Particle](Registry#particle) used to make the cloud. | String | `"poof"` | `true` |
| `wait-time-ticks` | Defines the wait time before the cloud is applied. During this time, the particles only spawn at the center of the cloud. | Integer | `10` | `true` |
| `duration-ticks` | Defines the maximum cloud age after `wait-time-ticks`. | Integer | `60` | `true` |
| `duration-ticks-on-use` | Defines the number of ticks the duration of the cloud is reduced when the potion effects are applied. | Integer | `0` | `true` |
| `reapplication-delay-ticks` | Defines the number of ticks before applying the potion effects. | Integer | `60` | `true` |
| `radius` | Defines the radius of the cloud. | Float | `5` | `true` |
| `radius-on-use` | Defines the amount the radius changes upon applying the effect. Normally negative. | Float | `0` | `true` |
| `radius-per-tick` | Defines the amount the radius changes per tick. Normally negative. | Float | `0` | `true` |
| `remove-cloud` | **Since 4.0 Beta 19.** Allows you to remove spawned clouds during plugin reload. | Boolean | `false` | `false` |
| `use-gravity` | Defines whether the cloud should respect gravity. | Boolean | `false` | `true` |
| `can-target-entities` | Defines whether the spell should only spawn on a targeted entity. This is checked before `can-target-location`. | Boolean | `true` | `true` |
| `can-target-location` | Defines whether this spell should only spawn on a [targeted location](Spell-Configuration#block-target). This is checked after `can-target-entities`. | Boolean | `true` | `true` |
| **Before 4.0 Beta 17**:<br/>`potion-effects` | String list of potion effects, each following the format: `potion duration amplifier ambient particles icon`.<br>- `potion`: [potion type](Registry#potion-effect-type)<br>- `duration`: integer defining server tick duration<br>- `amplifier`: integer<br>- `ambient`: boolean<br>- `particles`: boolean<br>- `icon`: boolean | String List |  | `false` |
| **Since 4.0 Beta 17**:<br/>`potion-effects` |  | [[Potion Effect List]] |  | `true` |


## Particle-specific options:

### `Trail`:

> [!NOTE]
> Since 4.0 Beta 19.

Used by particles: `trail`

The following options should be under a `trail` section.

| Option | Type | Default |
|:-------|:----:|:-------:|
| `color` | [Color](Other-Data-Types#color) |  |
| `duration` | Integer |  |
| `target-offset` | [Vector](Other-Data-Types#vector) | `0,0,0` |
| `target-relative-offset` | [Vector](Other-Data-Types#vector) | `0,0,0` |


### `DustOptions`:

Used by particles: `dust`

| Option | Type | Default |
|:-------|:----:|:-------:|
| `size` | Float | `1` |
| `dust-color` | [Color](Other-Data-Types#color) | `"#FF0000"` |


### `DustTransition`:

> [!NOTE]
> **Since 4.0 Beta 17.**

Used by particles: `dust_color_transition`

Options under a `dust-transition` section.

| Option | Type | Default |
|:-------|:----:|:-------:|
| `color` | [Color](Other-Data-Types#color) | `ff0000` (red) |
| `to-color` | [Color](Other-Data-Types#color) | `000000` (black) |
| `size` | Integer | `1` |


### `Spell`:

> [!NOTE]
> **Since 4.0 Beta 18.**

Used by particles: `effect`, `instant_effect`

| Option | Type |
|:-------|:----:|
| `power` | Float | `true` |
| `color` | [Color](Other-Data-Types#color) |


### `Geyser`:

> [!NOTE]
> **Since 4.0 Beta 19.**

Used by particles: `geyser`, `geyser_plume`

Options under a `geyser` section.

| Option | Type |
|:-------|:----:|
| `water-blocks` | Integer |


### `GeyserBase`:

> [!NOTE]
> **Since 4.0 Beta 19.**

Used by particles: `geyser_base`, `geyser_poof`

Options under a `geyser` section.

| Option | Type |
|:-------|:----:|
| `water-blocks` | Integer |
| `burst-impulse` | Float |


### `ItemStack`:

Used by particles: `item`

| Option | Type |
|:-------|:----:|
| `material` | [Material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html) |


### `BlockData`:

Used by particles: `block`, `falling_dust`, `dust_pillar`, `block_crumble`, `block_marker`

| Option | Type |
|:-------|:----:|
| `material` | [Block Data](Other-Data-Types#block-data) |


### `Color`:

> [!NOTE]
> **Since 4.0 Beta 17.**

Used by particles:
- `entity_effect` (supports Alpha)
- `tinted_leaves` - since `1.21.5`
- `flash` - since `1.21.9`

| Option | Type | Default |
|:------:|:----:|:-------:|
| `color` | Integer | `0xff0000` |
| **Since 4.0 Beta 18:**<br/>`color` | [Color](Other-Data-Types#color) | `color` (1st) |
| **Since 4.0 Beta 17:**<br/>`argb-color` | [ARGB color](Other-Data-Types#argb-color) | **Before 4.0 Beta 18:**<br/>`null`<br/><br/>**Since 4.0 Beta 18:**<br/>`color` (2nd) |


### `shriek`:

> [!NOTE]
> **Since 4.0 Beta 18.**

| Option | Type | Default |
|:-------|:----:|:-------:|
| `shriek-delay` | Integer | `0` |


### `sculk_charge`:

> [!NOTE]
> **Since 4.0 Beta 18.**

| Option | Type | Default |
|:-------|:----:|:-------:|
| `sculk-charge-rotation` | Float | `0` |


### `dragon_breath`:

> [!NOTE]
> **Since 4.0 Beta 18.**

| Option | Type | Default |
|:-------|:----:|:-------:|
| `dragon-breath-power` | Float | `1` |



# Example:

```yml
particlecloud:
    spell-class: ".targeted.ParticleCloudSpell"
    particle-name: explosion_normal
    wait-time-ticks: 10
    duration-ticks: 100
    duration-ticks-on-use: 0
    reapplication-delay-ticks: 10
    radius: 3
    radius-on-use: 0
    radius-per-tick: 0.01
    potion-effects:
        - slowness 40 1 true true true
```

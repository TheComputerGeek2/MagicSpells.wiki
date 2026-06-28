[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/instant/TimeSpell.java)

```yml
spell-class: ".instant.TimeSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` - **Since 4.0 Beta 19** |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

This spell changes the time of the world the caster is in. Spell Power does not affect this spell.

# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| **Before 4.0 Beta 19:**</br>`time-to-set`</br></br>**Since 4.0 Beta 19:**</br>`time` **as an alternative** | This is a number from `0` to `24000`. Some approximate values are: `0` is dawn, `6000` is noon, `12000` is dusk, and `18000` is midnight. | Integer | `0` |
| `str-announce` | The message to send to all players in the world when the time is changed. | [Rich Text](Expression#rich-text) | **Before 4.0 Beta 19**</br>`"The sun suddenly appears in the sky."`</br></br>**Since 4.0 Beta 19**</br>`""` |
| `add-time` | **Since 4.0 Beta 19.** | Boolean | `false` |
| `set-player-time` | **Since 4.0 Beta 19.** To reset player time, and sync it with world time, use `time: 0` with this enabled. | Boolean | `false` |



# Example:

```yaml
Dawn:
    spell-class: ".instant.TimeSpell"
    name: Dawn
    cast-item: blaze_rod
    str-announce: The sun is finally rising!
    time-to-set: 22550
    cooldown: 200
```

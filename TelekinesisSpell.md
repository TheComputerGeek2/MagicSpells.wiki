[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/TelekinesisSpell.java)

```yml
spell-class: ".targeted.TelekinesisSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that allows you to manipulate levers, pressure plates and buttons (see [targeted block](Spell-Configuration#block-target) options).



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `check-plugins` | Alert other plugins about block changes. | Boolean | `true` |



# Example:

```yml
telekinesis:
    spell-class: ".targeted.TelekinesisSpell"
    description: Manipulate switches and buttons remotely.
    cast-item: stick
    cooldown: 15
    range: 20
    cost:
        - mana 5
    str-cost: 5 mana
    str-no-target: You must target a switch or button.
```

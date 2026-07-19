[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/SaveLocationSpell.java)

```yml
spell-class: ".targeted.SaveLocationSpell"
```

> [!IMPORTANT]
> Introduced in 4.0 Beta 19.



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

Targeted location spell, which can store specific location properties in the player-caster's variables, such as: world, position, or rotation.



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description |
|:-------|:-----------:|
| `variable-world` | **String [Variable](Variables)** name |
| `variable-[x,y,z,yaw,pitch]` | **Numeric/String [Variable](Variables)** name |



# Example:

```yml
save_target_block:
    spell-class: ".targeted.SaveLocationSpell"
    helper-spell: true
    variable-x: temp_x
    variable-y: temp_y
    variable-z: temp_z
```

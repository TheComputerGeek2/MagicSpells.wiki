[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/MobGoalEditSpell.java)

```yml
spell-class: ".targeted.MobGoalEditSpell"
```

> [!WARNING]
> Introduced in **4.0 Beta 14**.



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Modifies Mob Goals of an entity.


# Configuration:

- You can find configuration info [here](Mob-Goals).
- Only `remove-all` supports dynamic values through [string](Expression#string) expressions.



# Example:

```yml
follow_me:
    spell-class: ".targeted.MobGoalEditSpell"
    always-granted: true
    cast-item: stick
    add:
      - goal: path_to
        priority: 1
        data:
            position:
                x: "%var:meta_location_x%"
                y: "%var:meta_location_y%"
                z: "%var:meta_location_z%"
```

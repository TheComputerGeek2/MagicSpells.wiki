[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/CloseDialogSpell.java)

```yml
spell-class: ".targeted.CloseDialogSpell"
```

> [!IMPORTANT]
> **Since 4.0 Beta 19.**



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Closes a dialog for the player target and returns them to the previous non-dialog or game menu screen.



# Example:

```yml
close_dialog:
    spell-class: ".targeted.CloseDialogSpell"
    helper-spell: true
```

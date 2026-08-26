[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/AnvilInputSpell.java)

```yml
spell-class: ".targeted.CommandStorageSpell"
```

> [!IMPORTANT]
> **Since 4.0 Beta 19.**



# Description:

Instant spell, capable of storing [command storage](https://minecraft.wiki/w/Command_storage_format) data into MagicSpells variables. Numeric variables can store numeric storage data; string variables will attempt to parse the data of any type to string, but if it fails, it will store the raw NBT found (e.g. arrays will store the stringified `["a", "b"]`).



# Configuration:

These options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Type |
|:------:|:----:|
| `tag` | String |
| `container-id` | [Namespaced key](https://minecraft.wiki/w/Resource_location) (Defaults to `minecraft` namespace) |
| `variable` | [Variable](Variables) name |



# Example:

```yml
variables:
    temp_array: {type: playerstring}

storage:
    spell-class: ".ExternalCommandSpell"
    always-granted: true
    do-variable-replacement: true
    command-to-execute: ['data modify storage magicspells:temp array append value "item"']

storage_cmd:
    spell-class: ".instant.CommandStorageSpell"
    always-granted: true
    variable: temp_array
    container-id: magicspells:temp
    tag: array
```

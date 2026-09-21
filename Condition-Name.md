[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/NameCondition.java)

[Modifier](Modifiers) condition: `name`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the player's username or display name is equal to the one passed. This does work with other entities and it does not support the space character - use the [`customname`](Condition-Custom-Name) condition instead.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `name` - Supports [formatted text](Expression#formatted-text)
```yml
- name (name) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

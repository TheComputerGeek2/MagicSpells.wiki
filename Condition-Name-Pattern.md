[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/NamePatternCondition.java)

[Modifier](Modifiers) condition: `namepattern`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Passes if the entity's name, or the player's username or display name matches the regex pattern specified.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `pattern` - Java [regex](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html) pattern
```yml
- namepattern (pattern) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

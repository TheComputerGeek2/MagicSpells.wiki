[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/AlwaysCondition.java)

[Modifier](Modifiers) condition: `always`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` |



# Description:

Passes always, just like `chance 100`, but without any extra processing and math. These mechanics are useful when you don't care about the condition but want to perform a modifier action directly.


## [String Format](Modifiers#string-format-condition) Options:

```yml
- always [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

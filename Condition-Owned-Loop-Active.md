[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/OwnedLoopActiveCondition.java)

[Modifier](Modifiers) condition: `ownedloopactive`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `false` |



# Description:

Checks if the target currently has a loop active that was cast by the caster.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `loop` - [`LoopSpell`](LoopSpell) internal name
- `operator` - **Before 4.0 Beta 14.** [Operator](Modifiers#operator)
- `amount` - **Before 4.0 Beta 14.** Integer - amount of loops if they were stacked
```yml
- ownedloopactive (loop)(operator)(value) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

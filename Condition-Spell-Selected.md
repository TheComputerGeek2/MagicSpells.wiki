[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/SpellSelectedCondition.java)

[Modifier](Modifiers) condition: `spellselected`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` (checks caster's `modifiers`) |



# Description:

Passes if the currently selected spell of the player's cast/bound item passes the filter.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `filter` - [Spell Filter](Spell-Filter#legacy-string)
```yml
- spellselected (filter) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

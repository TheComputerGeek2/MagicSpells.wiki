[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/SpellCastStateCondition.java)

[Modifier](Modifiers) condition: `spellcaststate`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

Passes if this spell's cast state matches the one specified.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `state` - `normal`, `on_cooldown`, `missing_reagents`, `cant_cast`, `no_magic_zone`, or `wrong_world`
```yml
- spellcaststate (state) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

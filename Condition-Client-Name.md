[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/conditions/ClientBrandNameCondition.java)

[Modifier](Modifiers) condition: `clientname`

> [!WARNING]
> **Since 4.0 Beta 14.**



# Properties:

| Property | Value |
|:--------:|:-----:|
| Has Entity Target | `true` |
| Has Location Target | `true` (caster) |



# Description:

If the client didn't send this information, the brand name will be `null`. For the Notchian client this name defaults to `vanilla`. Some modified clients report other names such as `forge` & `fabric`.


## [String Format](Modifiers#string-format-condition) Options:

Arguments:
- `client` - Client brand name
```yml
- clientname (client) [modifier action]
```



## [Section Format](Modifiers#section-format-condition) Options:

(Unsupported for now.)

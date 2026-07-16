[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/command/SpellbookSpell.java)

```yml
spell-class: ".command.SpellbookSpell"
```



# [Spell Effect Positions](Spell-Effects#effect-positions):

* `delayed` - Plays the effect on the player who used the SpellBook.



# Description:

This spell creates a SpellBook block at the [targeted block](Spell-Configuration#block-target). The "Spell Book" block teaches players which right-click it a specific spell. You can pass a spell to be bound to the block using [the cast command](Commands#ms-cast-self) or [subspell `args`](Cast-arguments#args). You can also optionally pass the number of uses this SpellBook provides. If none are passed, `default-uses` are used for that amount. Uses may be a negative number to specify infinite uses.

A created SpellBook block can only be destroyed by opped players or players with the `magicspells.advanced.spellbook` permission (nobody has it by default).



# Configuration:

**Since 4.0 Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `spellbook-block` | Block type required for this spell to bind it to. | String | `"bookshelf"` | `false` |
| `default-uses` | If no uses are passed with spell cast arguments, this is the amount used. | Integer | `-1` | `false` |
| `destroy-when-used-up` | Defines whether to destroy the SpellBook block (set to an air block) when uses are depleted. | Boolean | `false` | `false` |
| `str-usage` | Sent if no spell cast arguments are passed. | [Rich Text](Expression#rich-text) | `"Usage: /cast spellbook <spell> [uses]"` | `true` |
| `str-no-spell` |  | [Rich Text](Expression#rich-text) | `"You do not know a spell by that name."` | `true` |
| `str-learned` |  | [Rich Text](Expression#rich-text) | `"You have learned the %s spell!"` | `true` |
| `str-no-target` |  | [Rich Text](Expression#rich-text) | `"You must target a bookcase to create a spellbook."` | `true` |
| `str-cant-teach` |  | [Rich Text](Expression#rich-text) | `"You can't create a spellbook with that spell."` | `true` |
| `str-cant-learn` |  | [Rich Text](Expression#rich-text) | `"You cannot learn the spell in this spellbook."` | `true` |
| `str-learn-error` |  | [Rich Text](Expression#rich-text) |  | `true` |
| `str-cant-destroy` |  | [Rich Text](Expression#rich-text) | `"You cannot destroy a bookcase with a spellbook."` | `true` |
| `str-has-spellbook` |  | [Rich Text](Expression#rich-text) | `"That bookcase already has a spellbook."` | `true` |
| `str-already-known` |  | [Rich Text](Expression#rich-text) | `"You already know the %s spell."` | `true` |


## Additional Placeholders:

* `str-cast-self`, `str-cant-learn`, `str-already-known`, and `str-learned`:
    - `%s`: Spell name.

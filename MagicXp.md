# Description:

Magic Schools or MagicXP is a feature by which casting spells lets a player earn a value named "magic xp".
- MagicXp is stored in the `MagicSpells/exp` directory every minute, saved on quit; loaded on plugin reload or player join. If `general.yml` has `separate-player-spells-per-world`, then schools are per world.
- The MagicXp value can be compared using [modifier](Modifiers) conditions:
  - `magicxpabove`, with the format `school1:amount1,school2:amount2,...` (e.g. `magicxpabove cool-school:5 require`)
  - `magicxpbelow`, with the format `school1:amount1,school2:amount2,...` (e.g. `magicxpbelow cool-school:10 require`)


## Auto-Learn:

If `magic-xp-auto-learn` is enabled, whenever the player casts a spell, an amount of XP is granted to the schools listed in the spell's `xp-granted` list. The plugin will look for all spells which list that school in `xp-required`, and if the player has enough XP to learn that spell, as configured, the player will learn it.



# Configuration:

In `general.yml`:

| Option | Description | Type | Default |
|:------:|:------------|:----:|:-------:|
| `enable-magic-xp` | If enabled, MagicXP will be enabled. | Boolean | `false` |
| `str-xp-header` | Message sent wwhen [`/ms magicxp`](Commands#ms-magicxp) is executed, this line is sent first as the "header". Then, `str-no-xp` is sent if the player has no xp, or all Magic Schools and the player's Xp in them is printed. | [Rich Text](Expression#rich-text) | Empty |
| `str-no-xp` | Message send when [`/ms magicxp`](Commands#ms-magicxp) is executed and the player has no xp. | [Rich Text](Expression#rich-text) | Empty |
| `magic-xp-auto-learn` | Earning XP will let the player [auto-learn](#auto-learn) spells.  | Boolean | `false` |
| `str-xp-auto-learned` | Message sent if `magic-xp-auto-learn` is enabled, and a spell was learned due to earning enough required [[MagicXp]]. Additional placeholder `%s` can be used to return the spell's name in the message. | [Rich Text](Expression#rich-text) | `"You have learned the %s spell!"` |


Under `magic-schools` section, specify Magic Schools, by specifying:
- The section key, used as the internal MS name for a school.
- The value, which will be the stylised name and colored name of the school.

Example:
```yml
magic-schools:
  cool-school: "<aqua>Cool School"
  fire-school: "<red>Fire School"
```


## Spell configuration:

Configure spells to award Magic XP upon successful cast. Awarding XP can be configured to [auto-learn](#auto-learn) spells. Use the following spell options:
- `xp-required` list which configures how much XP the player needs to have in other schools before casting this spell would be able to reward xp in the `xp-granted` list.
- `xp-granted` list which configures how much XP the player is granted, if they have enough XP in schools configured by `xp-required`.

Example:
```yml
some-spell:
    # . . .
    xp-required:
      - cool-school 3
    xp-granted:
      - fire-school 1
```

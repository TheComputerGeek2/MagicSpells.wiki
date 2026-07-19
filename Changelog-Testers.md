> [!NOTE]
> `4.0 Beta 19` has been tested on `26.1.2` and `26.2`.

<!--
  Please don't use relative links to the wiki page, as this ensures the markdown is valid in Releases.

  Commits since last build: https://github.com/TheComputerGeek2/MagicSpells/compare/4.0-Beta-18...main
  Commits since last edit: https://github.com/TheComputerGeek2/MagicSpells/compare/70f0dbb...main
-->



## Additions:

- Added [`.targeted.PathfindToSpell`](http://github.com/TheComputerGeek2/MagicSpells/wiki/PathfindToSpell), a targeted entity spell, which prompts a Mob entity to pathfind and move to a position in the entity's world.
- Added [`.targeted.SaveLocationSpell`](http://github.com/TheComputerGeek2/MagicSpells/wiki/SaveLocationSpell), a targeted location spell, which stores the location properties in optional variables.
- Added [`.instant.DialogSpell`](https://github.com/TheComputerGeek2/MagicSpells/wiki/DialogSpell) capable of configuring and opening [vanilla dialog menus](https://minecraft.wiki/w/Dialog) for players.
- Added `.targeted.CloseDialogSpell`, which closes a dialog and returns the target to the previous non-dialog or game menu screen.
- Added [`.instant.AnvilInputSpell`](https://github.com/TheComputerGeek2/MagicSpells/wiki/AnvilInputSpell), which opens an anvil view for a player, then awaits for the user to submit input.



## Fixes:

- Fixed an issue introduced in the previous test build regarding the migration of Entity Data to its own entity-sections - the data was only being read from the new config keys, not using old keys as fallback.
- Fixed an issue where once all `charges` were depleted, you had to wait for the full cooldown because the true cooldown was set. Instead, the spell will only be "considered" on cooldown until the next recharge, while all charges are depleted.

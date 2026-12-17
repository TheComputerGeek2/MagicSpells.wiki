> [!NOTE]
> `4.0 Beta 20` has been tested on `26.1.2` , `26.2`, `26.3`.

<!--
  Please don't use relative links to the wiki page, as this ensures the markdown is valid in Releases.

  Commits since last build: https://github.com/TheComputerGeek2/MagicSpells/compare/4.0-Beta-19...main
  Commits since last edit: https://github.com/TheComputerGeek2/MagicSpells/compare/dbaf4246200abcf572676ac16622f6a082db7349...main
-->



## Additions:
- `DataSpell` can now be cast at locations in order to retrieve [location-specific data values](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/util/data/DataLocation.java). On main cast, it checks for an available entity target first before it checks locations.
- `RewindSpell` can now be cleansed using the `CleanseSpell`, and the `rewind:(spellFilter)` cleanse entry.
- Added `sort-mode` to `MenuSpell`'s `options`, allowing values `first`, `last`, or `none`. When using a list of `slots`, this option will only place the items in the first or last empty slot in an attempt to sort them.
- Added a modifiable `meta_held_item_slot` meta variable.
- Added `velocity` (Vector) option to `VelocitySpell`, `null` by default. If not `null`, the spell will apply the direct velocity specified instead of calculating it from the target's direction and `speed`.


## Changes:

- `StunSpell` no longer has the `interval` option. Expiration of the spell used to be checked on `interval` for non-players, and only on attempted movement for players, but it is now based on `duration`. The previous behaviour meant a player would be considered stunned, even past the spell's duration, until they attempt to move. Movement of non-player entities is now cancelled instead of them being teleported on `interval`.
- Spell effect offset options will now be applied to armor stands spawned with the `armorstand` spell effect changes on the `projectile` effect position during flight, just as they are applied to any entity spawned with the `entity` spell effect. This change affects the following spells: `ProjectileSpell`, `ParticleProjectileSpell`, `OrbitSpell`, and `HomingMissleSpell`.
- `armorstand` spell effect is now playable on spell effect positions other than `projectile`. Added `duration` (Integer).
- Armor stands spawned with the `armorstand` or `entity` spell effects will now rotate their head on the pitch axis to align to the destination they were teleported to during "flight". They are the only entity whose pitch head pose does not align to the teleportation destination. This already was the case on the `ParticleProjectileSpell`, and it now affects the following:
    - `orbit` and `buff` spell effect positions
    - `projectile` spell effect positions on the `ProjectileSpell`, `OrbitSpell`, and `HomingMissleSpell`
- In `4.0 Beta 19` the `itemcooldown` spell effect was given Magic Item support under the `item` option, which normally only supported material type, as well as a `key` option. To avoid confusion, Magic Item support was reverted as it'll be more intuitive to rely on the `key` rather than implying the cooldown is applied to the exact item match, when in reality it used the item's own "cooldown group".


## Fixes:

- Fixed issues with `.targeted.CarpetSpell`:
  - The spell no longer searches for a surface to start carpet radius placement based on block light occlusion, but rather on whether the block is solid.
  - When placing a carpet, the spell no longer places it if the block is `air` "OR" if the block below is solid; rather, it requires that both conditions are met with "AND".
- Fixed an issue where `variable-mods-target` required a player caster even if the owner of the modified variable is the target and the caster is irrelevant.

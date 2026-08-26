> [!NOTE]
> `4.0 Beta 19` has been tested on `26.1.2` and `26.2`.



## Breaking Changes:

- Removed `/ms util download/update/saveskin` and their permissions (`magicspells.command.util.download/update/saveskin`).
- `/ms magicitem` syntax changed from `<magicItem> [amount] [player]` to `<players> <magicItem> [amount] --drop-leftover`.
- The `-p:<power>` flag has changed on `/ms cast` commands to `--power <power>` or `-p <power>`.



## Changes:

- All commands now support MC entity selectors.
- `/ms reload [players]` - now supports multiple entities.
- `/ms resetcd` - now supports multiple living entities and offline players instead of just an online player.
- `/ms mana reset/add/set/updaterank` - now supports multiple players.
- `/ms cast as/on` - now supports a living entity selector instead of just a player.
- `/ms cast at` - now supports the tilde (`~`) and caret (`^`) notation for coordinates, `--power` flag, as well as `[spellArgs]`.
- In `mana.yml` the options `default-prefix`, `default-color-full`, and `default-color-empty` (and rank's `prefix`, `color-full`, and `color-empty`) have been replaced in favour of `default-bar-format` (and rank's `bar-format`) as [Formatted Text](https://github.com/TheComputerGeek2/MagicSpells/wiki/Expression#formatted-text).
- Added `text-format` to `general.yml` as a replacement for `text-color`.
- The `default` parameter in the `%arg:<index>:<default>%` placeholder is now optional (evaluates into an empty string).
- The `item` option in `itemcooldown` now supports **Magic Item String**.
- Spell files (files named `spell*.yml`) can now recursively be stored in spell folders (named `spells*`), not just on the first level - applies to spell folders too.
- `TimeSpell` can now target players when cast as a sub-spell.
- Removed the default `TimeSpell` message for `str-announce` for convenience.
- `ReflectSpell` now properly inverts the caster-target relationship for "redirected" targeted spells.
- `ReflectSpell` can now additionally redirect `BeamSpell`, `BlockBeamSpell`, `ProjectileSpell`, `HomingProjectileSpell`, `ItemProjectileSpell`, and `ParticleProjectileSpell`.
- Applied many performance optimisations regarding EffectLib parameter caching and the placement of permission checks.
- `ParticleCloudSpell` now calls spell target events. The application of potion effects can now be prevented by no magic zones, `target-modifiers`, etc.



## Additions:

- Added `disable-slots` to `armorstand` spell effect. Boolean, defaulting to `true`.
- New Entity Data options:
    - [Entity](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/entity/class-use/Entity.html):
        - `no-physics`, `persistent`, and `invulnerable` - Boolean
        - `fire-ticks` and `freeze-ticks` - Integer
        - `visual-fire` - `true`, `false`, or `not_set`.
        - `pose` - [Pose](https://jasperlorelai.eu/paperdocs/-/org/bukkit/entity/Pose.html)
        - `pose-fixed` - Boolean,`false` by default
        - `scoreboard-tags` - Aside from a list of strings of tags to add, you can instead now use it as a configuration sections with a `clear` boolean flag, or with a `add`/`remove` list of tags to modify.
        - `passengers` - List of [Entity Data](https://github.com/TheComputerGeek2/MagicSpells/wiki/Entity-Data)
    - [Living Entity](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/entity/class-use/LivingEntity.html):
        - `can-pickup-items` - Boolean
        - `max-health` - Double
    - [Mob](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/entity/class-use/Mob.html):
        - `aware` - Boolean
        - `mob-goals`:
            - `remove-all` - Boolean
            - `remove-types` - List of [GoalType](https://jasperlorelai.eu/paperdocs/-/com/destroystokyo/paper/entity/ai/GoalType.html)
            - `remove-vanilla` - List of [VanillaGoal](https://jasperlorelai.eu/paperdocs/-/com/destroystokyo/paper/entity/ai/VanillaGoal.html)
            - `remove` - List of [Namespaced Keys](https://minecraft.wiki/w/Resource_location)
            - `add` - List of Mob Goal configurations
    - [AbstractSkeleton](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/entity/class-use/AbstractSkeleton.html):
        - `skeleton` section:
            - `should-burn-in-day` - Boolean
    - [Tameable](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/entity/class-use/Tameable.html):
        - `tamed-owner` - Boolean - sets the entity as tamed and the recipient as its owner (caster of the spell or target of a Buff).
    - `armor_stand`:
        - `armor-stand` section:
            - `disable-slots` - Bool or a list of [EquipmentSlot](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/EquipmentSlot.html).
            - `equipment-locks` - List of configuration sections with options `slot` ([EquipmentSlot](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/EquipmentSlot.html)) and `lock` ([LockType](https://jasperlorelai.eu/paperdocs/-/org/bukkit/entity/ArmorStand.LockType.html)).
    - `cat`:
        - `cat` section:
            - `sound-variant` - [Cat Sound Variant](https://github.com/TheComputerGeek2/MagicSpells/wiki/Registry#cat-sound-variants)
    - `chicken`:
        - `chicken` section:
            - `variant` - [Chicken Variant](https://github.com/TheComputerGeek2/MagicSpells/wiki/Registry#chicken-variants)
            - `sound-variant` - [Chicken Sound Variant](https://github.com/TheComputerGeek2/MagicSpells/wiki/Registry#chicken-sound-variants)
    - `copper_golem`:
        - `copper-golem` section:
            - `weathering-state` - [WeatheringCopperState](https://jasperlorelai.eu/paperdocs/-/io/papermc/paper/world/WeatheringCopperState.html)
            - `golem-state` - [Copper Golem State](https://jasperlorelai.eu/paperdocs/-/org/bukkit/entity/CopperGolem.State.html)
            - `oxidizing` - May be `unset`, in which case oxidation happens naturally; `waxed`, in which case it is disabled; or a (Long type) number of ticks until the next weathering state.
    - `command_minecart`:
        - `minecart` section:
            - `command` - String
    - `cow`:
        - `cow` section:
            - `variant` - [Cow Variant](https://github.com/TheComputerGeek2/MagicSpells/wiki/Registry#cow-variants)
            - `sound-variant` - [Cow Sound Variant](https://github.com/TheComputerGeek2/MagicSpells/wiki/Registry#cow-sound-variants)
    - `falling_block`:
        - `falling-block` section:
            - `cancel-drop` and `hurt-entities` - Boolean
            - `damage-per-block` - Float
            - `max-damage` - Integer
    - [Frictional](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/io/papermc/paper/entity/class-use/Frictional.html):
        - `friction-state` - `true`, `false`, or `not_set`
    - `goat`:
        - `goat` section:
            - `has-left-horn`, `has-right-horn`, and `screaming` - Boolean
    - `hoglin`:
        - `hoglin` section:
            - `immune-to-zombification` and `able-to-be-hunted` - Boolean
    - `mannequin`:
        - `mannequin` section:
            - `immovable` - Boolean
            - In a `skin-parts` section, boolean options for `cape`, `jacket`, `left-sleeve`, `right-sleeve`, `left-pants`, `right-pants`, and `hats`.
            - `description` - [Rich Text](https://github.com/TheComputerGeek2/MagicSpells/wiki/Expression#rich-text)
            - `main-hand` - [MainHand](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/MainHand.html)
            - `profile` section:
                - `name` - String
                - `uuid` - UUID formatted String
                - `body`, `cape`, `elytra` - [Namespaced Key](https://minecraft.wiki/w/Resource_location)
                - `model` - [SkinModel](https://jasperlorelai.eu/paperdocs/-/org/bukkit/profile/PlayerTextures.SkinModel.html)
    - [Minecart](https://jasperlorelai.eu/paperdocs/org.bukkit.entity.minecart/org/bukkit/entity/class-use/Minecart.html):
        - `minecart` section:
            - `max-speed` - Double
            - `slow-when-empty` - Boolean
            - `display-block-offset` - Integer
            - `display-block` - [Block Data](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#block-data)
    - `pig`:
        - `pig` section:
            - `variant` - [Pig Variant](https://github.com/TheComputerGeek2/MagicSpells/wiki/Registry#pig-variants)
            - `sound-variant` - [Pig Sound Variant](https://github.com/TheComputerGeek2/MagicSpells/wiki/Registry#pig-sound-variants)
    - `piglin`:
        - `piglin` section:
            - `can-hunt` - Boolean
            - `dancing` - Integer ticks
    - [Piglin Abstract](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/entity/class-use/PiglinAbstract.html):
        - `piglin` section:
            - `immune-to-zombification` - Boolean
    - [Raider](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/entity/class-use/Raider.html):
        - `raider` section:
            - `patrol-leader`, `can-join-raid`, and `celebrating` - Boolean
    - `salmon`:
        - `salmon` section:
            - `variant` - [Salmon Variant](https://jasperlorelai.eu/paperdocs/-/org/bukkit/entity/Salmon.Variant.html)
    - [Sittable](https://jasperlorelai.eu/paperdocs/org.bukkit.entity/org/bukkit/entity/class-use/Sittable.html):
        - `sitting` - Boolean 
    - `shulker`:
        - `shulker` section:
            - `attach-face` - [Block Face](https://jasperlorelai.eu/paperdocs/-/org/bukkit/block/BlockFace.html) - Only cartesian block faces are allowed (N, E, S, W, up, and down)
            - `peek` - Float (`0.0` - `1.0`)
    - `vindicator`:
        - `vindicator` section:
            - `johnny` - Boolean
    - `zombie_nautilus`:
        - `zombie-nautilus` section:
            - `variant` - [Zombie Nautilus Variant](https://github.com/TheComputerGeek2/MagicSpells/wiki/Registry#zombie-nautilus-variants) 
    - `zombie_villager`:
        - `zombie-villager` section:
            - `profession` - [Villager Profession](https://jasperlorelai.eu/paperdocs/-/org/bukkit/entity/Villager.Profession.html)
            - `type` - [Villager Type](https://jasperlorelai.eu/paperdocs/-/org/bukkit/entity/Villager.Type.html)
- Added `.targeted.ApplyEntityDataSpell` with `entity` Entity Data to apply to the targeted entity.
- Added `.targeted.EntityRemoveSpell`, which removes non-player entity targets from the world without the death animation.
- Added `levitating` and `levitated` modifier conditions.
- Added `key` ([Identifier](https://minecraft.wiki/w/Identifier)) option to `itemcooldown` spell effect, referring to all items with the cooldown group with that key. This option takes precedence over `item`.
- Added `item-model` ([Identifier](https://minecraft.wiki/w/Identifier)) to **Magic Items** (string and section) format.
- Added `ignore-cast-item-item-model` to `general.yml`.
- `.instant.TimeSpell`:
    - Added `time` as an alias to `time-to-set`.
    - Added `add-time` and `set-player-time` boolean toggles. Player time can be reset with `time: 0`.
- `.targeted.PasteSpell`:
    - Added `paste-structure-void` (boolean, defaults to `false`) - Toggle whether `structure_void` within the schematic will be placed or ignored.
    - Added `prevent-overwrite` - May be a boolean or a ([Predicate](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#predicate) of [Material](https://jasperlorelai.eu/paperdocs/-/org/bukkit/Material.html), but exclusively block types) - When unspecified or empty, all blocks are overwritten like usual. When `true`, after filtering out `paste-air` & `paste-structure-void`, this option will prevent the paste from succeeding if a schematic block overrides any block in the world. When a Predicate, it only prevents overwriting of blocks that match the predicate. For example, you can allow the replacement of blocks that have the [`#replaceable`](https://minecraft.wiki/w/Block_tag_(Java_Edition)#replaceable) tag (plants, liquids, water, etc. - **but also `light` blocks**). But you can easily prevent extra blocks with the predicate, like `light`, `barrier`, `bedrock`, etc.

      ```yml
      prevent-overwrite: "!#replaceable && (light && bedrock && barrier)"`
      ```
    - Added `transformations`, a section list of [affine transformations](https://github.com/TheComputerGeek2/MagicSpells/wiki/PasteSpell#transformation) applied before pasting, such as `translation`, `rotation`, or `inverse`.

- Added `.instant.WeatherSpell`:
    - `rain` and `thunder` - Boolean values, unset by default.
    - `duration-clear`, `duration-weather`, `duration-thunder` - Integer ticks. These options override the default randomised weather clocks caused by `rain` & `thunder`.
    - `player-weather` - Ignores all other options because it affects only the player weather. Can be `clear`, `downfall` or `reset`.
- Added `experience` spell effect with integer options `level` and `progress` (`[0, 100]` interval), and a `reset` boolean option. The spell effect can fake the change in experience level and/or progress for the player target of the effect.
- Added `require-supported-item` to `EnchantSpell`, a boolean option, defaulting to `true`. When disabled, this allows items which are normally not supported by an enchantment to be enchanted on the item. This will always pass for `book`.
- Added options to `ParticleCloudSpell` for configuring the appearance of the `trail` particle. Under a `trail` section, you can now configure `color` ([Color](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#color)), `duration` (Integer), `target-offset` ([Vector](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#vector)), and `target-relative-offset` ([Vector](https://github.com/TheComputerGeek2/MagicSpells/wiki/Other-Data-Types#vector)).
- Added options to configure the `26.2` geyser particles:
    - To the `particles` spell effect and the `ParticleCloudSpell`: Under a `geyser` section, you can use `water-blocks` (Integer) and `burst-impulse` (Float).
    - To the `effectlib` effects: `geyserWaterBlocks` (Integer) and `geyserBurstImpulse` (Float).
- Added `remove-cloud` to `ParticleCloudSpell`, a boolean option, defaulting to `false`. This allows you to remove spawned clouds during plugin reload.
- Added [`.targeted.PathfindToSpell`](http://github.com/TheComputerGeek2/MagicSpells/wiki/PathfindToSpell), a targeted entity spell, which prompts a Mob entity to pathfind and move to a position in the entity's world.
- Added [`.targeted.SaveLocationSpell`](http://github.com/TheComputerGeek2/MagicSpells/wiki/SaveLocationSpell), a targeted location spell, which stores the location properties in optional variables.
- Added [`.instant.DialogSpell`](https://github.com/TheComputerGeek2/MagicSpells/wiki/DialogSpell) capable of configuring and opening [vanilla dialog menus](https://minecraft.wiki/w/Dialog) for players.
- Added `.targeted.CloseDialogSpell`, which closes a dialog and returns the target to the previous non-dialog or game menu screen.
- Added [`.instant.AnvilInputSpell`](https://github.com/TheComputerGeek2/MagicSpells/wiki/AnvilInputSpell), which opens an anvil view for a player, then awaits for the user to submit input.
- Added [`.instant.CommandStorageSpell`](https://github.com/TheComputerGeek2/MagicSpells/wiki/AnvilInputSpell), which
- Added `potion-color` (Color) to `HomingProjectileSpell` and `ProjectileSpell` to configure the thrown potion color of `thrownpotion`, `splashpotion`, and `lingeringpotion` projectile types.



## Fixes:

- Fixed an issue with `ImbueSpell` failing to accept items without any item components.
- Fixed an issue with `LevitateSpell` not toggling off active levitation when cast as a sub-spell.
- Fixed issue [#1070](https://github.com/TheComputerGeek2/MagicSpells/issues/1070) where the `meta_absorption` meta variable did not update the `max_absorption` attribute introduced in `1.20.2` before setting absorption, causing the value to be clamped down to the existing max absorption, which is `0` by default.
- Fixed an issue with `meta_experience_points` not accepting float values, but only integer values, while its acceptable value range is `0.0` to `1.0`.
- Fixed an issue with the `switch` expression function by EvalEx failing to compare numeric values properly.
- The `attributedefault` modifier condition now properly checks against the default attributes of the target entity type, not the server's default attributes.
- Fixed an issue with `ParticleCloudSpell` failing when the `trail` and `vibration` particles were used. `trail` now has new options to configure the particle appearance. The way `vibration` plays in the particle cloud makes less sense to be available in the spell, so the spell plays the default potion particles instead.
- Fixed an issue where once all `charges` were depleted, you had to wait for the full cooldown because the true cooldown was set. Instead, the spell will only be "considered" on cooldown until the next recharge, while all charges are depleted.
- Fixed a possible `ConcurrentModificationException` thrown by the `BuffSpell` start/end monitor.
- Fixed an issue that caused `PassiveSpell` trigger priority configuration to not be functional since it was introduced (e.g. `dismount_highestpriority` in string triggers, or `priority` in the section type).

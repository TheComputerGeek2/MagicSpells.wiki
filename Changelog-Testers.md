> [!NOTE]
> `4.0 Beta 19` has been tested on `26.1.2`.

<!--
  Please don't use relative links to the wiki page, as this ensures the markdown is valid in Releases.

  Commits since last build: https://github.com/TheComputerGeek2/MagicSpells/compare/4.0-Beta-18...main
  Commits since last edit: https://github.com/TheComputerGeek2/MagicSpells/compare/af42d81...main
-->



### Breaking Changes:

- Removed `/ms util download/update/saveskin` and their permissions (`magicspells.command.util.download/update/saveskin`).
- `/ms magicitem` syntax changed from `<magicItem> [amount] [player]` to `<players> <magicItem> [amount] --drop-leftover`.
- The `-p:<power>` flag has changed on `/ms cast` commands to `--power <power>` or `-p <power>`.



### Changes:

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



### Additions:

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
- Added `key` (namespaced key) option to `itemcooldown` spell effect, referring to all items with the cooldown group with that key. This option takes precedence over `item`.



## Fixes:

- Fixed an issue with `ImbueSpell` failing to accept items without any item components.
- Fixed an issue with `LevitateSpell` not toggling off active levitation when cast as a sub-spell.
- Fixed issue [#1070](https://github.com/TheComputerGeek2/MagicSpells/issues/1070) where the `meta_absorption` meta variable did not update the `max_absorption` attribute introduced in `1.20.2` before setting absorption, causing the value to be clamped down to the existing max absorption, which is `0` by default.

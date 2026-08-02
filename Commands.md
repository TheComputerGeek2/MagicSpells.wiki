[Source code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/commands/)

# Command List:

| Command<br/><sub><code>&lt;&gt;</code> - required</sub><br/><sub><code>[]</code> - optional</sub> | Description | Permissions (Default) |
|:-------------------------------------------------------------------------------------------------:|:------------|:---------------------:|
| <a id=ms-help></a> |  |  |
| `/ms help [command]` | Displays command help or the list of existing commands. | `magicspells.command.help` (Everyone) |
| <a id=ms-reload></a> |  |
| `/ms reload [player]` | Reloads MagicSpells. If a player is specified, then it reloads their spellbook. | `magicspells.command.reload` (OP)<br/>`magicspells.command.reload.spellbook` (OP) |
| <a id=ms-reloadeffectlib></a> |  |  |
| `/ms reloadeffectlib` | Reloads EffectLib, the shaded version inside MagicSpells. | `magicspells.command.reload.effectlib` (OP) |
| <a id=ms-taskinfo></a> |  |  |
| `/ms taskinfo` | Displays information about how many MagicSpells and EffectLib Bukkit tasks are active. This is helpful for monitoring performance. | `magicspells.command.taskinfo` (OP) |
| <a id=ms-resetcd></a> |  |  |
| `/ms resetcd [player] [spell]` | Reset cooldown:<br/>- `player` can be `*` to refer to all online players.<br/>- `spell` can be `*` to refer to all spells. | `magicspells.command.resetcd` (OP) |
| <a id=ms-mana-show></a> |  |  |
| `/ms mana show`<br/>Alias: `/mana` | Display your mana. | `magicspells.command.mana.show` (OP) |
| <a id=ms-mana-reset></a> |  |  |
| `/ms mana reset [player]` | Reset mana of yourself or another player. | `magicspells.command.mana.reset` (OP) |
| <a id=ms-mana-setmax></a> |  |  |
| `/ms mana setmax [player] <amount>` | Set the max mana of yourself or another player. | `magicspells.command.mana.setmax` (OP) |
| <a id=ms-mana-add></a> |  |  |
| `/ms mana add [player] <amount>` | Add mana to yourself or another player. | `magicspells.command.mana.add` (OP) |
| <a id=ms-mana-set></a> |  |  |
| `/ms mana set [player] <amount>` | Set your or another player's mana to a new value. | `magicspells.command.mana.set` (OP) |
| <a id=ms-mana-updaterank></a> |  |  |
| `/ms mana updaterank [player]` | Update your or another player's mana rank if it does not match the targets's [mana rank permissions](Permissions#mana-ranks). | `magicspells.command.mana.updaterank` (OP) |
| <a id=ms-variable-show></a> |  |  |
| `/ms variable show <variable> [player]` | Display value of a variable. | `magicspells.command.variable.show` (OP) |
| <a id=ms-variable-modify></a> |  |  |
| `/ms variable modify <variable> <player> <varMod>` | Modify a variable's value. | `magicspells.command.variable.modify` (OP) |
| <a id=ms-magicitem></a> |  |  |
| **Before 4.0 Beta 19:**<br/>`/ms magicitem <magicItem> [amount] [player]`<br/><br/>**Since 4.0 Beta 19:**<br/>`/ms magicitem <player> <magicItem> [amount] --drop-leftover` | Give players Magic Items. | `magicspells.command.magicitem` (OP) |
| <a id=ms-util-download></a> |  |  |
| **Before 4.0 Beta 19:**<br/>`/ms util download <url> <fileName>` | Download a file from the specified URL and save it with the specified name. | `magicspells.command.util.download` (OP) |
| <a id=ms-util-update></a> |  |  |
| **Before 4.0 Beta 19:**<br/>`/ms util update <url> <fileName>` | This behaves the same as the download command, except it can overwrite existing files. | `magicspells.command.util.update` (OP) |
| <a id=ms-util-saveskin></a> |  |  |
| **Before 4.0 Beta 19:**<br/>`/ms util saveskin [player]` | Save a player's current skin data to a readable file. | `magicspells.command.util.saveskin` (OP) |
| <a id=ms-util-listgoals></a> |  |  |
| **Since 4.0 Beta 14:**<br/>`/ms util listgoals [uuid]` | List a Mob's goals. | `magicspells.command.util.listgoals` (OP) |
| <a id=ms-profilereport></a> |  |  |
| `/ms profilereport` | Save profile report to a file. | `magicspells.command.profilereport` (OP) |
| <a id=ms-debug></a> |  |  |
| `/ms debug [level]` | Toggle MagicSpells debug mode. Optionally provide a debug level. | `magicspells.command.debug` (OP) |
| <a id=ms-magicxp></a> |  |  |
| `/ms magicxp`<br/>Alias: `/magicxp` | Display your [[MagicXp]]. | `magicspells.command.magicxp` (OP) |
| <a id=ms-cast-self></a> |  |  |
| <code>/ms cast self \<spell\> [-p](#power-parameter) [spellArgs]</code><br/>Alias: `/cast` & `/c` | Cast a spell. | `magicspells.command.cast.self` (Everyone)<br>`magicspells.command.cast.self.helper` (OP) - to be able to cast helper spells |
| <a id=ms-cast-as></a> |  |  |
| <code>/ms cast as \<player/UUID\> \<spell\> [-p](#power-parameter) [spellArgs]</code> | Force a player to cast a spell. | `magicspells.command.cast.as` (OP) |
| <a id=ms-cast-on></a> |  |  |
| **Before 4.0 Beta 14:**<br/>`/ms cast on <player/UUID> <spell>`<br/><br/>**Since 4.0 Beta 14:**<br/><code>/ms cast on \<player/UUID\> \<spell\> [-p](#power-parameter) [spellArgs]</code> | Cast a spell on an entity. | `magicspells.command.cast.on` (OP) |
| <a id=ms-cast-at></a> |  |  |
| `/ms cast at <spell> <world> <x> <y> <z> [pitch] [yaw]`<br/><br/>**Since 4.0 Beta 19** additional arguments are:<br/><code>[-p](#power-parameter) [spellArgs]</code> | Cast a spell at a location. | `magicspells.command.cast.at` (OP) |



# Power parameter:

- With this parameter you can define spell power the spell is cast with.
- Access to the power parameter can be toggled using the `magicspells.command.cast.power` permission (given to OPs only by default).
- You define it as a "flag":
  - **Before 4.0 Beta 19:** `-p:<power>` (e.g. `-p:1.5`)
  - **Since 4.0 Beta 19:** `--power <power>` or `-p <power>` (e.g. `--power 1.5`)



---
<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2><i>Magic without writing Java</i></h2>
    <h6><i>This is just some padding so that the header linking experience is better.</i></h6>
    <br>
    <img src="https://files.jasperlorelai.eu/magicspells/images/readme_icon.png" alt="MagicSpells Icon">
    <hr>
</div>

# Description:

Modifiers allow an action to take place when a condition is met upon a spell being cast. For example, spells can require a condition to pass to be cast successfully.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/main/core/src/main/java/com/nisovin/magicspells/castmodifiers)



# Configuration:

There are two types of modifier configurations:
* Single - Action done based on one condition.
* Modifier collections - Action to do based on multiple conditions. A pass condition can be specified where you can decide if the collection passes when ALL conditions pass or if ANY of the listed conditions passing is enough for the whole collection to pass. XOR defines that the collection can pass only if one of the listed conditions passes.

You can take a closer look at modifier collections [on this guide](Modifier-Collections), but on this page, we will only cover modifiers that are paired with a condition and an action for the condition.

Modifiers are a general spell option that contains a list of strings. Each of these strings contains a modifier, a pair with one condition and one action. The format for a modifier can be seen below. What's specified in round brackets is always required, what's specified in square brackets is only required if the condition or action expects a `var` value - more about these variables will be covered on the Modifier Conditions and Modifier Actions pages.

### <code>([condition](#conditions)) [condition var] ([action](#actions)) [action var]<code>

You can specify a string to be sent to the caster of the spell if all modifiers fail to cast using the option `str-modifier-failed`. You can also send a string if a specific modifier fails by separating the message from the modifier with `$$`. Here's an example:
```yml
modifiers:
    - onground require$$You must be on the ground to cast this spell!
    # Color code supported
    - day required$$&4It must be &6day &4for this spell to cast successfully.
```

If you prepend the character `!` (and surround the modifier string in quotes because YAML will screech at you), the condition outcome would be inverted. Say your modifier is `day require`. An inverted version, a condition that would only pass if it's nighttime, could be `day deny` and `night require`, but it can also be `"!day require"`.

You might ask what the point of this is. There is a modifier action `castinstead (spell)` that will cast a different specified spell if the condition passes. So you could have something like `day castinstead setNight`.

Some conditions do not have a dualistic sibling (e.g. night and day), an inverted version of the condition. Say you configured the modifier `facing` to cast a spell if you're facing west - you would use `facing west castinstead (spell)`. Now, if you want this other spell to only be cast if the caster is not facing west but some other direction, you can use `"!facing west castinstead (spell)"`.



# Conditions:

## String Format Condition:

**String Format Condition** references the simple list of strings:
```yml
- (condition) [condition arg] (action) [action arg]
```


## Section Format Condition:

(Not implemented yet.)


### Conditions:

- [`absorption`](Condition-Absorption)
- [`advancement`](Condition-Advancement)
- [`age`](Condition-Age)
- [`alive`](Condition-Alive)
- [`always`](Condition-Always)
- [`angle`](Condition-Angle)
- [`attribute`](Condition-Attribute)
- [`attributebase`](Condition-Attribute-Base)
- [`attributedefault`](Condition-Attribute-Default)
- [`beneficial`](Condition-Beneficial)
- [`biome`](Condition-Biome)
- [`blocking`](Condition-Blocking)
- [`blocktag`](Condition-Block-Tag)
- [`buffactive`](Condition-Buff-Active)
- [`buildable`](Condition-Buildable)
- [`burnable`](Condition-Burnable)
- [`canpickupitems`](Condition-Can-Pickup-Items)
- [`cast`](Condition-Cast)
- [`chance`](Condition-Chance)
- [`chestcontains`](Condition-Chest-Contains)
- [`clientname`](Condition-Client-Name)
- [`climbing`](Condition-Climbing)
- [`collection`](Condition-Collection)
- [`collidable`](Condition-Collidable)
- [`customname`](Condition-Custom-Name)
- [`customnamevisible`](Condition-Custom-Name-Visible)
- [`data`](Condition-Data)
- [`day`](Condition-Day)
- [`displayname`](Condition-Display-Name)
- [`distance`](Condition-Distance)
- [`durability`](Condition-Durability)
- [`elevation`](Condition-Elevation)
- [`entitytype`](Condition-Entity-Type)
- [`entitytypetag`](Condition-Entity-Type-Tag)
- [`facing`](Condition-Facing)
- [`falling`](Condition-Falling)
- [`fixedpose`](Condition-Fixed-Pose)
- [`fixedtime`](Condition-Fixed-Time)
- [`flying`](Condition-Flying)
- [`food`](Condition-Food)
- [`gamemode`](Condition-Game-Mode)
- [`gliding`](Condition-Gliding)
- [`griefpreventionisowner`](Condition-Grief-Prevention-Is-Owner)
- [`hasitem`](Condition-Has-Item)
- [`hasitemamount`](Condition-Has-Item-Amount)
- [`hasitemprecise`](Condition-Has-Item-Precise)
- [`hasmark`](Condition-Has-Mark)
- [`hasrecipe`](Condition-Has-Recipe)
- [`hasscoreboardtag`](Condition-Has-Scoreboard-Tag)
- [`hasspell`](Condition-Has-Spell)
- [`hastarget`](Condition-Has-Target)
- [`health`](Condition-Health)
- [`holding`](Condition-Holding)
- [`holdingprecise`](Condition-Holding-Precise)
- [`hoveringwith`](Condition-Hovering-With)
- [`inblock`](Condition-In-Block)
- [`incuboid`](Condition-In-Cuboid)
- [`innomagiczone`](Condition-In-No-Magic-Zone)
- [`input`](Condition-Input)
- [`inregion`](Condition-In-Region)
- [`isnpc`](Condition-Is-NPC)
- [`lastdamagetype`](Condition-Last-Damage-Type)
- [`lastlife`](Condition-Last-Life)
- [`leaping`](Condition-Leaping)
- [`leashed`](Condition-Leashed)
- [`level`](Condition-Level)
- [`levitated`](Condition-Levitated)
- [`levitating`](Condition-Levitating)
- [`lightlevel`](Condition-Light-Level)
- [`lineofsight`](Condition-Line-Of-Sight)
- [`lookingatblock`](Condition-Looking-At-Block)
- [`loopactive`](Condition-Loop-Active)
- [`mana`](Condition-Mana)
- [`maxmana`](Condition-Max-Mana)
- [`money`](Condition-Money)
- [`moonphase`](Condition-Moon-Phase)
- [`name`](Condition-Name)
- [`namepattern`](Condition-Name-Pattern)
- [`night`](Condition-Night)
- [`offhand`](Condition-Offhand)
- [`offhandprecise`](Condition-Offhand-Precise)
- [`onblock`](Condition-On-Block)
- [`oncooldown`](Condition-On-Cooldown)
- [`onfire`](Condition-On-Fire)
- [`onground`](Condition-On-Ground)
- [`onleash`](Condition-On-Leash)
- [`onsameteam`](Condition-On-Same-Team)
- [`onteam`](Condition-On-Team)
- [`openslots`](Condition-Open-Slots)
- [`outside`](Condition-Outside)
- [`overblock`](Condition-Over-Block)
- [`overground`](Condition-Over-Ground)
- [`ownedbuffactive`](Condition-Owned-Buff-Active)
- [`ownedloopactive`](Condition-Owned-Loop-Active)
- [`oxygen`](Condition-Oxygen)
- [`passable`](Condition-Passable)
- [`permission`](Condition-Permission)
- [`pitch`](Condition-Pitch)
- [`playercount`](Condition-Player-Count)
- [`playeronline`](Condition-Player-Online)
- [`pluginenabled`](Condition-Plugin-Enabled)
- [`potioneffect`](Condition-Potion-Effect)
- [`power`](Condition-Power)
- [`pulseractive`](Condition-Pulser-Active)
- [`raining`](Condition-Raining)
- [`receivingredstone`](Condition-Receiving-Redstone)
- [`replaceable`](Condition-Replaceable)
- [`richerthan`](Condition-Richer-Than)
- [`riding`](Condition-Riding)
- [`riptiding`](Condition-Riptiding)
- [`roof`](Condition-Roof)
- [`rotation`](Condition-Rotation)
- [`saturation`](Condition-Saturation)
- [`signtext`](Condition-Sign-Text)
- [`silent`](Condition-Silent)
- [`sleeping`](Condition-Sleeping)
- [`slotselected`](Condition-Slot-Selected)
- [`sneaking`](Condition-Sneaking)
- [`solid`](Condition-Solid)
- [`spellcaststate`](Condition-Spell-Cast-State)
- [`spellselected`](Condition-Spell-Selected)
- [`spelltag`](Condition-Spell-Tag)
- [`sprinting`](Condition-Sprinting)
- [`storm`](Condition-Storm)
- [`swimming`](Condition-Swimming)
- [`targeting`](Condition-Targeting)
- [`targetmaxhealth`](Condition-Target-Max-Health)
- [`testforblock`](Condition-Test-For-Block)
- [`thundering`](Condition-Thundering)
- [`time`](Condition-Time)
- [`totemactive`](Condition-Totem-Active)
- [`underblock`](Condition-Under-Block)
- [`underwater`](Condition-Underwater)
- [`uptime`](Condition-Uptime)
- [`usingitem`](Condition-Using-Item)
- [`variable`](Condition-Variable)
- [`variablematches`](Condition-Variable-Matches)
- [`variablestringequals`](Condition-Variable-String-Equals)
- [`velocityactive`](Condition-Velocity-Active)
- [`wearing`](Condition-Wearing)
- [`wearinginslot`](Condition-Wearing-In-Slot)
- [`wearingprecise`](Condition-Wearing-Precise)
- [`world`](Condition-World)
- [`worldguardbooleanflag`](Condition-World-Guard-Boolean-Flag)
- [`worldguardmembership`](Condition-World-Guard-Membership)
- [`worldguardstateflag`](Condition-World-Guard-State-Flag)
- [`yaw`](Condition-Yaw)

#### [**Back To Top**](#configuration)



## Operator:

When `[operator]` is mentioned in the **ConditionVar**, the following operators have to be specified:
- Equals: `=` or `:`
- Less than: `<`
- Greater than: `>`



# Actions:

**Since 4.0 Beta 13** some of these actions support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Action | Description | Value | Value supports expressions |
|:-------|:------------|:-----:|:--------------------------:|
| `required` or `require` | If the condition fails to pass, the spell will fail. |  |  |
| `denied` or `deny` | If the condition passes, the spell will fail. |  |  |
| `power` or `empower` or `multiply` | If the condition passes, the Spell Power will be multiplied by the amount specified in **Value**. | Spell Power (Float) | `true` |
| `addpower` or `add` | If the condition passes, the amount specified in **Value** will be added to the current Spell Power. | Spell Power (Float) | `true` |
| `cooldown` | If the condition passes, the spell's cooldown will be set to the amount specified in **Value**. | Cooldown Seconds (Float) | `true` |
| `reagents` | If the condition passes, the spell's reagent cost quantity will be multiplied by the amount specified in **Value**. | Multiplier (Float) | `true` |
| `casttime` | If the condition passes, the spell's `cast-time` will be set to the amount specified in **Value**. | Cast Time seconds (Float) | `true` |
| `stop` | If the condition passes, no other modifiers for the spell will be processed. |  |  |
| `continue` | If the condition fails to pass, no other modifiers for the spell will be processed. |  |  |
| `cast` | If the condition passes, the spell specified in **Value** will be cast. | Internal Spell Name | `false` |
| `castinstead` | If the condition passes, the spell specified in **Value** will be cast instead of this spell. | Internal Spell Name | `false` |
| `variable` | If the condition passes, the variable modification specified in **Value** will be done. | [[VarMod\|Variable-Modification#variable-modifier-action]] | `true` |
| `string` | If the condition passes, the string variable specified in **Value** will be set to the new value. | Format: `stringVar newValue`. | **Since 4.0 Beta 14** |
| `message` | **Since 4.0 Beta 16.** If the condition passes, this sends a message to the caster. | [Rich Text](Expression#rich-text) | `true` |

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/castmodifiers/ModifierType.java)

#### [**Back To Top**](#configuration)

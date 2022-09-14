## Introduction

A short guide to using rule elements:

Note: This document refers to items, items are feats/ class features, spell effects, weapons basically anything that can be added to a character
Note: This interface is currently being developed and subject to change
Note: Take care when adding rule elements, make sure to do any troubleshooting/experimenting on a spare/blank token/actor
Note: People love to talk rule elements on the discord!  Ask for help or questions
Note: This document is not exhaustive



What are they?

A series of instructions applied to an item that modifies the character sheet in some way.  It's another way to automation without coding!

When would I use them?

For setting up modifiers, effects that apply to a character for example a barbarians Rage, bless/ inspire courage, etc.

How do they work

1. Enable the rules elements in-game settings -> configure settings -> system settings -> Advanced Rule Element UI
2. Check that they have been activated:
    - Open any item and check that the "rules" tab is revealed
3. Try some out, head to the compendia, and find spell effects, pick one and drag it to your character.
    - inspire courage is a good place to start.
4. Open up the spell effect you chose and look at Rules Tab notice text in the boxes, that is a rule element

A correctly created rule element will do the work of several lines of macro.  Once you get the hang of them it allows for easy automation.

### My First Rule Element

The first Rule Element for this guide is the Item Bonus of the Armbands of Athleticism
```json
{
    "key": "FlatModifier",
    "label": "Armbands of Athleticism",
    "selector": "athletics",
    "slug": "armbands-of-athleticism-1",
    "type": "item",
    "value": 2
}
```
They might be tricky to get the hang of.  These once set up, will save you lines and lines of code.

Let's break these down:
1. Key: This is the name given to the rule element within the code.
    - If this is not correct your rule with do nothing!
2. Label: Name your rule. Some rule elements will use this for displaying in the UI: e.g., `FlatModifier`, which will use the label for the modifier appearing in roll cards. If a label is omitted, the name of the rule element's parent item is used instead.
3. Selector: Specifies, or selects, what to apply your modifier to.
    - There is a list at the bottom of the document.
    - An incorrect selector will make your rule do nothing
    - Add the _id/ of an item to the selector to target a specific item or item type
4. Slug: If more than one rule element has the same selector and label, all but the first will be dropped. A slug allows one to work around this limitation. It is not usually needed, however, since rarely will the selector/label combination have any collisions to worry about.
4. Type: This is the modifier type,
    - With this set appropriately the modifier will be taken into account for bonus stacking rules
5. Value: the value can be minus if you are applying a penalty


A slightly more advanced case appears in inspire courage, only one of these contains the new element, so this guide will keep the other two "minified"
```json
{"key":"FlatModifier","label":"Inspire Courage","selector":"attack","type":"status","value":1}

{"key":"FlatModifier","label":"Inspire Courage","selector":"damage","type":"status","value":1}

{
    "key":"FlatModifier",
    "label":"Inspire Courage (vs fear)",
    "predicate":{
        "all":[
            "fear"
        ]
    },
    "selector":"saving-throw",
    "type":"status",
    "value":1
}
```
6. Predicate:  If you want your bonus to apply only at certain times, like only vs. fear, you can use a predicate, which comes in three modes:
    - "all": if everything in the list is present for a roll the modifier is applied
    - "any": if at least one in the list is present the modifier is applied
    - "not": if at least one item in the list is present the modifier is not applied
    - an incorrect predicate will make your rule act unexpectedly, these are case sensitive.
    - predicates currently enjoy automation from the spell save button and weapon attacks/damage by querying all their traits. They can also be set in Macros.

## Basic Rule Elements

This and the following section will present basic variations of all Rule Elements, most of these can be enhanced with the advanced Rule Element controls later in this guide.

### Flat Modifier

In the introduction Flat Modifiers got a lot of spotlights already, but they are good to introduce one more of the major automation features, brackets:

FlatModifier
```json
{
    "key": "FlatModifier",
    "selector": "damage",
    "label": "Rage",
    "predicate": {
        "not": [
            "agile", 
            "rage"
        ]
    },
    "value": {
        "brackets": [
            { 
                "end": 6, 
                "value": 2 
            },
            { 
                "start": 7,
                "end": 14,
                "value": 6
            },
            { 
                "start": 15, 
                "value": 12 
            }
        ]
    }
}
```
Brackets, by default, use the Level of the player or monster the Rule is attached to. This Modifier adds the Barbarian Rage Damage the way a Fury Instinct Barbarian does.

For some cases, like a swashbuckler's precise strikes, "damageCategory" can be used to change the damage to precision damage, "damageType" can be used to change the damage to "fire" for certain barbarians.

It is possible to query different values, as is explained in the advanced controls sections.

### Immunity, Weakness, Resistance

You can add immunity, weakness, resistance (IWR) to a creature with rule elements.  The automation for application of damage is not complete yet but this rule element lets you easily track your IWR.  Using any of them is quite straightforward.

example (fire weakness)
```json
{
    "key": "Weakness",
    "type": "fire",
    "value": 5
}
```

But they can also be handed roll syntax to evaluate the value.

example (negative resist equal to half level minimum 1)
```json
{
    "key": "Resistance",
    "type": "negative",
    "value": "max(1,floor(@actor.level/2))"
}
```

Immunity can be to a damage type or a condition.

example (bleed immunity)
```json
{
    "key": "Immunity",
    "type": "bleed"
}
```

You can also set exceptions.

example (resist all except force)
```json
{
    "key": "Resistance",
    "type": "all",
    "value": 5,
    "except": "force"
}
```

You cannot set the type to a damage type or condition that does not exist however, if you added a resistance to "holy" damage the resistance would not appear, but changing the type to "good" would allow it to show up.  Unique resistances, such as resistance 10 to ranged weapons, need to be handled as unique abilities instead.

### Fast Healing

The FastHealing rule element can provide a reminder that you have fast healing active on the character.

LifeBoost
```json
{
    "key": "FastHealing",
    "value": "@item.level * 2"
}
```

### Damage Dice

A Damage Dice Rule element adds additional Dice to damage or critical damage rolls. The example adds 3d6 piercing damage to a critical strike with an improvised weapon.

DamageDice
```json
{
    "critical": true,
    "key": "DamageDice",
    "selector": "damage",
    "diceNumber": 3,
    "dieSize": "d6",
    "damageType": "piercing",
    "predicate": {
        "all": [
            "improvised"
        ]
    },
    "label": "Shattering Strike"
}
```

dieSize and damageType can be omitted to add additional damage dice of the type and size that the weapon already has to the damage.

The diceNumber or dieSize properties can be set in a value brackets object, examples for such use are in the advanced section. Targeting a very specific weapon with this rule is also explained in the advanced section.

The DamageDice rule element can also pass traits to the roll.

```json
{
    "key": "DamageDice",
    "selector": "jaws-damage",
    "traits": ["poison"]
}
```
These can be used regardless of whether dice are added or not.  However, these traits are not "functional" in the way normally added traits are. So adding `deadly-d8` would show on the chat card but would not be factored into the damage on a critical. Since they only add on damage they also cannot be used to trigger parts of the attack roll, for example a weapon being given the poison trait vs an NPC with a bonus to AC vs poison would not be automated using this. A more comprehensive and functional trait adding rule element will be added later.

### Base Speed

To add a base speed value, maybe with a Fly Spell Effect or with a feat granting a climbing speed a Base Speed Rule can be used.

The speed rule elements were built for the familiars, with the intention of refactoring the PCs to use the same data structure for speed. That refactoring has not (yet?) happened.

BaseSpeed
```json
{
    "key": "BaseSpeed",
    "selector": "fly",
    "value": 30
}
```
The selector for the Base Speed Element differs from the list of selectors at the end of this file by omitting the "-speed" part.

### Fixed Proficiency

This Rule Element can be used well for Animal Form and similar spells, as the name suggests it sets the proficiency to the given value. It appears in the game as a modifier to the skill that makes up for the difference.

FixedProficiency
```json
{
    "key": "FixedProficiency",
    "selector": "athletics",
    "value": 9
}
```

The Fixed Proficiency Rule supports a label and a name if the label is not unique.

### Strike

This rule element is a bit trickier in that there are a lot of necessary fields. The easiest way to create your own custom strike would be to start from a finished strike like the monk's Tiger Claw strike here.

Strike
```json
{
    "key": "Strike",
    "category": "unarmed",
    "damage": {
        "base": {
            "damageType": "slashing",
            "dice": 1,
            "die": "d8"
        }
    },
    "group": "brawling",
    "label": "Tiger Claw",
    "traits": [
        "agile",
        "finesse",
        "unarmed",
        "nonlethal"
    ]
}
```

If necessary an "ability": "int"-entry could be used for a strike that scales its to-hit with intelligence, as the "Spiritual Weapon" Spell could. This works with the other 3 character ability shorthands too. To add a Flat part to the damage like an ability modifier, add an additional Flat Modifier Element.  An optional `"range": 30` parameter can be given to denote the range of an attack.  This only accepts a number or `null`.  It no longer needs to specify melee.

### Note

The Note Rule Element adds additional text to the chat output of a roll. The Example (taken from the Alchemist's Evasion Feat) adds a reminder to all reflex saves about the feat. The text in the title field will be put into `<strong>` tags automatically

Note
```json
{
    "key":"Note",
    "selector":"reflex",
  "title": "{item|name}",
    "text":"<p class='compact-text'> When you roll a success on a Reflex save, you get a critical success instead.</p>"
}
```

for damage Rolls, it is possible to set a message only on a critical roll or only on a normal hit.
```json
{
  "key": "Note",
  "selector": "damage",
  "text": "<p class='compact-text'><strong>Axiomatic Rune</strong> When you critically succeed at an attack roll with this weapon against a chaotic creature, instead of rolling, count each weapon damage die as average damage rounded up (3 for d4, 4 for d6, 5 for d8, 6 for d10, 7 for d12).</p>",
  "outcome": ["criticalSuccess"]
}
```

### Dexterity Modifier Cap

Some spells and items, while not armor, do impose a cap on the dexterity modifier. For those, a Dexterity Modifier Cap can be set per Rule Element.

DexterityModifierCap
```json
{
    "key": "DexterityModifierCap",
    "value": 5
}
```

### Sense

A Rule Element for Feats, Spells, and Items that grant additional senses or increase the acuity of existing ones. For an unusual sense, a label should be provided.

Sense
```json
{
    "key": "Sense",
    "selector": "darkvision"
}
```
```json
{
    "acuity": "imprecise",
    "key": "Sense",
    "range": 30,
    "selector": "scent"
}
```
For these Rules, the Label is queried from the language database.

### Weapon Potency and Striking

The weapon potency and striking rule elements do basically the same as the flat modifier and damage dice rule elements, but with the additional feature of properly changing the damage rolls for things like backstabber (+2 to damage with a +3 potency rune) and deadly (more dice if striking rune).

WeaponPotency
```json
{
    "key": "WeaponPotency",
    "selector": "{item|_id}-attack",
    "value": 1
}
```
Striking
```json
{
    "key": "Striking",
    "selector": "{item|_id}-damage",
    "value": 1
}
```

Another Example would be the Handwraps of mighty blows at +1 striking:
```json
{
    "key": "WeaponPotency",
    "predicate":{
        "all":[
            "unarmed"
        ]
    },
    "selector": "attack",
    "value": 1
}
```
Striking
```json
{
    "key": "Striking",
    "predicate":{
        "all":[
            "unarmed"
        ]
    },
    "selector": "damage",
    "value": 1
}
```

### Multiple Attack Penalty

The Multiple Attack Penalty rule element can change the MAP Progression of specific strikes, or the character as a whole. The two sample Rule Elements implement a flurry ranger, put them on an Effect item and they'll make you hit very often

MultipleAttackPenalty
```json
{
    "key":"MultipleAttackPenalty",
    "predicate": {
        "all": [
            "agile",
            "hunted-prey"
        ]
    },
    "roll-options": [
        "all"
    ],
    "selector":"attack",
    "value":-2
}
```
```json
{
    "key":"MultipleAttackPenalty",
    "predicate": {
        "all": [
            "hunted-prey"
        ],
        "not": [
            "agile"
        ]
    },
    "roll-options": [
        "all"
    ],
    "selector":"attack",
    "value":-3
}
```

### Lose Hit Points

The LoseHitPoints rule element is for effects that remove max and current HP from an actor. The only use in the system is Drained currently, but anything else that works similarly can be automated with it. This example below removes the actor's level from hit points. The difference between this and a negative FlatModifier to hp is that this also reduces the current HP on application, effectively damaging the actor at the same time as reducing the maximum.

```json
{
    "key": "LoseHitPoints",
    "value": "@actor.level"
}
```

### Adjust Strike

AdjustStrike allows you to modify the properties of an existing strike by adding a trait from the strike. You must provide a definition for the strikes to be modified. You can define the adjustment to hit specific weapon names/slugs, such as the example below which adds the trip trait to the wolf jaws strike when flanking.

```json
{
    "definition": {
        "all": ["weapon:wolf-jaws"]
    },
    "key": "AdjustStrike",
    "mode": "add",
    "predicate": {
        "all": ["self:flanking"]
    },
    "property": "weapon-traits",
    "value": "trip"
}
```

Any roll option can be used in the definition, so a rule element to add sweep to all finesse weapons can be done. Note that you want to provide the full roll option in the definition. `weapon:trait:finesse` instead of just `finesse`.

Currently, only the `add` mode is supported. In the future other modes are planned to be added to allow for the removal or overriding of traits.

### Adjust Modifier

AdjustModifier allows you to take a named modifier from some source and modify it before applying it. This is useful for feats that do things like breaking stacking rules like this rule from Mountain Stance that modifies the bonus from Bracers of Armor to allow for stacking of otherwise unstackable bonuses without the need to use a separate macro.

```json
{
    "key": "AdjustModifier",
    "mode": "add",
    "relabel": "PF2E.SpecificRule.MountainStance.BracersOfArmor",
    "selector": "ac",
    "slug": "bracers-of-armor",
    "value": 4
}
```

Note that this combines with the flat modifier on the Bracers of Armor

```json
{
    "key": "FlatModifier",
    "selector": "ac",
    "slug": "bracers-of-armor",
    "type": "item",
    "value": 1
}
```

The AdjustModifer searches for the bonus with the same selector with the same slug and adds 4. This supports add, multiply, and override so you could double a bonus, increase it by 50%, or replace it entirely with a static number as well by changing the mode. Relabel relabels the bonus, in this case it will appear as `Mountain Stance w/ Bracers of Armor` with the relabel field referring to our system localization files, but straight text in there works to provide a custom label.

### Token Light

The TokenLight rule element can be used to add light to a token with an effect. It should contain all the needed Foundry data for a light source, so any additional data you want to pass can be done. We suggest using a sample token to get the light looking good for you then take the values from that token to fill in the needed data for the rule element. The properties of the value object correspond with the Foundry API's [LightData](https://foundryvtt.com/api/data.LightData.html) definition. The `dim` and `bright` properties can be bracketed.

```json
{
    "key": "TokenLight",
    "value": {
        "animation": {
            "intensity": 4,
            "speed": 1,
            "type": "torch"
        },
        "bright": 20,
        "color": "#9b7337",
        "dim": 40,
        "shadows": 0.2
    }
}
```

### Critical Specialization

You can define critical specialization conditions for abilities using the CriticalSpecialization rule element. Set a predicate for the conditions they get critical specialization. Barbarian Brutality for example:

```json
{
    "key": "CriticalSpecialization",
    "predicate": {
        "all": ["self:effect:rage", "weapon:melee"]
    }
}
```

By default these pull the critical specialization from the weapon group of the weapon, but these can be override. Spike Launcher, for example, is a firearm but uses the bow critical specialization. So this same rule element is used to tell the system that if you meet the requirements for critical specialization the text should be that of the bow.

```json
{
    "alternate": true,
    "key": "CriticalSpecialization",
    "predicate": {
        "all": ["weapon:id:{item|_id}"]
    },
    "text": "PF2E.Item.Weapon.CriticalSpecialization.bow"
}
```

This is just a call to the localization path for the bow weapon specialization. You can type any text in this to define your own.

### Substitute Roll

The SubstituteRoll rule element allows you to manually set the result of a roll. This is mostly useful for assurance, but may be expanded to be how the system handles abilities like Devise a Stratagem, or Perfected Form.

Assurance is done in two parts, one is the SubstituteRoll and the other is an AdjustModifier to remove all non proficiency modifiers.

```json
{
    "key": "SubstituteRoll",
    "label": "PF2E.SpecificRule.SubstituteRoll.Assurance",
    "selector": "{item|flags.pf2e.rulesSelections.assurance}",
    "slug": "assurance",
    "value": 10
}
```

```json
{
    "key": "AdjustModifier",
    "predicate": {
        "all": ["substitute:assurance"],
        "not": ["bonus:type:proficiency"]
    },
    "selector": "{item|flags.pf2e.rulesSelections.assurance}",
    "suppress": true
}
```

The flags are set by the ChoiceSet rule element on the Assurance feat.

### Martial Proficiency

The MartialProficiency rule element creates a proficiency in a definable set of weapons.  This RE from the Gunslinger class for example

```json
{
    "definition": {
        "all": [
            "weapon:category:martial"
        ],
        "any": [
            "weapon:group:firearm",
            "weapon:tag:crossbow"
        ]
    },
    "key": "MartialProficiency",
    "label": "PF2E.SpecificRule.MartialProficiency.MartialFirearmsCrossbows",
    "slug": "martial-firearms-crossbows",
    "value": 2
}
```

This creates an expert (2) proficiency in all martial firearms and crossbows. A separate AE-Like rule can then increase the proficiency to master (3) by referencing the slug provided by this RE like so:

```json
{
    "key": "ActiveEffectLike",
    "mode": "upgrade",
    "path": "system.martial.martial-firearms-crossbows.rank",
    "value": 3
}
```

### ActiveEffect-Like

The ActiveEffect-Like Rule Element is incredibly powerful. It is more performant, flexible, and reliable than core Foundry active effects.  The values it writes are done before many of the other steps of data preparation, making it safe to set flags that other rule elements can read from.  This rule element from the barbarian dedication feat sets a flag that the barbarian instincts can pick up in their predicates to change the damage dealt to be correct for the dedication.  By setting the flag under `flags.pf2e.rollOptions...` it can be read by predicates like those set by `ToggleProperty` or `FlatModifier`.  Setting flags with this should be considered more reliable than the other rule elements since we know it comes before all other rule elements in data preparation.  Best practice is also `camelCaseForPropertyNames`.

Example (Barbarian Dedication flag) (See RollOption below for an easier implementation of some types of flags)
```json
{
	"key": "ActiveEffectLike",
	"mode": "upgrade",
	"path": "flags.pf2e.rollOptions.all.barbarianDedication",
	"value": 1
}
```

These flags can be stored as boolean, but JavaScript interprets non-zero numbers as true, and 0 as false.  So a value of `"@actor.level - 15"` would be read as true until the actor reached level 15, then turn false.  At level 16 the flag would again be read as true.

We can also store custom modifiers.  Each feat in the barbarian dedication has this rule element on it using the `add` mode to count the number of feats taken from the dedication.

```json
{
	"key": "ActiveEffectLike",
	"mode": "add",
	"path": "flags.pf2e.barbarianArchetype.featCount",
	"value": 1
}
```

This is paired with a flat modifier rule element on the Barbarian Resiliency feat to add 3 HP for every taken feat.

```json
{
	"key": "FlatModifier",
	"selector": "hp",
	"value": "3 * @actor.flags.pf2e.barbarianArchetype.featCount"
}
```

The upgrade mode can also be used to increase ranks like so

```json
{
	"key": "ActiveEffectLike",
	"mode": "upgrade",
	"path": "system.skills.rel.rank",
	"value": 1
}
```

Lastly this rule element is able to use brackets, like this rule element from Acrobat Dedication

```json
{
	"key": "ActiveEffectLike",
	"mode": "upgrade",
	"path": "system.skills.acr.rank",
	"value": {
		"brackets": [{
			"end": 6,
			"start": 1,
			"value": 2
		}, {
			"end": 14,
			"start": 7,
			"value": 3
		}, {
			"start": 15,
			"value": 4
		}]
	}
}
```

The brackets used in this are the same as any other rule element, however care should be taken to not rely on other rule elements or active effects to modify the bracketed value.  Character level, item level, ability scores, and other values not modified by rule elements should be safe to bracket on.  Bracketing on the rank of a skill or weapon proficiency will not be safe since these are modified by other rule elements and the order of data preparation may yield unreliable results.

The modes available for use are 'multiply', 'add', 'downgrade', 'upgrade', and 'override'.  It can write numbers, strings, and booleans and the value field accepts roll syntax similar to other rule elements.

you can add a field "priority" to control the order of application of the AE-likes. The lower the value the earlier the AE like gets applied during data preparation. without specifying they will default to 10 for multiply, 20 for add, 30 for downgrade, 40 for upgrade and 50 for override, making override usually effectively ignore all other AElikes.

### RollOption

RollOption is an new extension of the AE-like rule element, but made to be easier to use for setting roll options.  It should be seen as the successor to the now depreciated SetProperty RE.  A RollOption RE has two mandatory fields: `domain` and `option`. These correspond to the place under `pf2e.flags.roll-options` that the property is set.  The option is the thing that gets predicated on in other rule elements. So unlike ToggleProperty or the AE like example barbarian flag above you don't need to type out the entire path, or even set mod, value, etc. Only the domain and the name of the option have to be set up. Below is an alternative to the system's current rage effect RE.

Example RollOption (rage effect)
```json
{
    "key": "RollOption",
    "domain": "all",
    "option": "rage"
}
```

You can use any domain or option, but not all types of rolls check all domains for options.  For example an Athletics roll does not check the `damage-roll` or `ac` domains.  All rolls check the `all` domain, however we want to avoid overstuffing one domain. As a general rule use `all` if unsure or if multiple types of roll will predicate off this option.  Other rule elements can be told to check non-standard domains by adding the line `"roll-options":["domain1"]".  Notice that the brackets indicate an array, so you can include multiple domains to check, but you must have the brackets there.

You can also use RollOption to create toggleable checkboxes, as of PF2e 3.8 this takes over for the ToggleProperty rule element.

```json
{
    "domain": "ac",
    "key": "RollOption",
    "option": "nimble-dodge",
    "toggleable": true
}
```

### Choice Set

The Choice Set Rule Element is a highly flexible Rule Element, prompting a character to make a choice from a list of options. This choice is then stored as a flag on the actor, which can be referenced in other Rule Elements, using the data path "flags.pf2e.rulesSelections..".

ChoiceSet 
```json
{
	"key": "ChoiceSet",
    "choices": [{
        "label": "PF2E.TraitFire",
        "value": "fire"
    }, {
        "label": "PF2E.TraitWater",
        "value": "water"
    }, {
        "label": "PF2E.TraitEarth",
        "value": "earth"
    }, {
        "label": "PF2E.TraitAir",
        "value": "air"
    }]
}
```

Another use is for the choices to be the uuids of items. In combination with Grant Item, this is used for subclass selection, and features like the Dwarf's Clan Weapon.
 ```json
{
	"key":"ChoiceSet",
	"prompt":"Select a clan weapon.",
```
"prompt" creates a heading on the prompt, to tell the character what choice they are making.
```json
	"adjustName":false,
```
"adjustName" determines whether to edit the name of the original item to include the selection made.
```json
	"choices":[{
		"value":"Compendium.pf2e.equipment-srd.kJJvKm80KwWXPukV"
	}, {
		"value":"Compendium.pf2e.equipment-srd.BtncTx8EfxTsHqQI"
	}],
```
The choices are defined here. A label isn't needed if a uuid is supplied, as it will default to the item's name.
```json
	"label":"Clan Weapon",
	"flag":"clanWeapon",
```
"flag" manually sets the flag's name for the rulesSelections data path. This is useful if you do not want it to use the item's name.
```json
	"allowedDrops": {
	    "all": [
	        "item:level:0",
	        "item:trait:dwarf",
	        "item:type:weapon"
	    ],
	    "label":"level-0 dwarf weapon"}
        }
```
"allowedDrops" allows for other items to be dropped in, and defines which items are valid to be added. The "label" here is used to indicate what items can be dragged in.

You can also use a `"RollOption"` field, to store the choice on the actor as a flag. This adds a prefix to the Choice, so `"RollOption":"prefix"` would create a flag of `"prefix:choice"` on the actor. This is valuable when you wish to store the choice made, for reference on other items.

For an example, Canny Acumen uses a Choice Set to pick either one of the three saves, or Perception, and then an AELike to upgrade our proficiency in that choice.
```json
{
	"key":"ChoiceSet",
	"choices":[{
		"label":"PF2E.SavesFortitude",
		"value":"system.saves.fortitude.rank"
	},{
		"label":"PF2E.SavesReflex",
		"value":"system.saves.reflex.rank"
	},{
		"label":"PF2E.SavesWill",
		"value":"system.saves.will.rank"
	},{
		"label":"PF2E.PerceptionLabel",
		"value":"system.attributes.perception.rank"
	}]
}
```
```json
{
    "key": "ActiveEffectLike",
    "mode": "upgrade",
    "path": "{item|flags.pf2e.rulesSelections.cannyAcumen}",
    "value": {
        "brackets": [
            {
                "end": 16,
                "start": 1,
                "value": 2
            },
            {
                "start": 17,
                "value": 3
            }
        ]
    }
}
```

### Grant Item

The Grant Item Rule Element allows an item to be granted to a character by another item. This occurs when the item is first added to the actor, and the Rule Element will not work if added to items already on a character.

The example here is the Shield Block feature for Fighter, to grant then the Shield Block general feat.
```json
{
    "key": "GrantItem",
    "uuid": "Compendium.pf2e.feats-srd.jM72TjJ965jocBV8"
}
```
You can also use predicates to grant an item only to certain characters. This works like other predicates, and is useful for abilities and options granted depending on the character. Here, the Perpetual Infusion class feature grants a specific item depending on subclass. 
```json
{
    "key": "GrantItem",
    "replaceSelf": true,
    "uuid": "Compendium.pf2e.feats-srd.7LB00jkh6JaJr3vS",
    "predicate": {
        "all": [
            "self:feature:bomber"
        ]
    }
}
```
```json
{
    "key": "GrantItem",
    "replaceSelf": true,
    "uuid": "Compendium.pf2e.feats-srd.fzvIe6FwwCuIdnjX",
    "predicate": {
        "all": [
            "feature:chirurgeon"
        ]
    }
}
```
"replaceSelf" is used here to delete the original item once the Rule Element item is granted.

However, due to how Grant Item works, if a character is updated to meet the predicate after the rule has been added, the item still will not be granted. You can add `"reevaluateOnUpdate":true` to cause the Rule Element to check if the character meets the prerequisites at any point, at which point the GrantItem will execute. This is useful for features that grant you additional abilities if you meet their prerequisites at any point, such as Intimidating Prowess.

You can also use Grant Item with Choice Set, to allow the character to choose an item from a list, and grant it to themselves. This can be seen on the Rule Elements for subclass selection, such as the Druid's Order.
```json
{
    "key": "ChoiceSet",
    "adjustName": false,
    "prompt": "Select a Druidic Order."
        "choices":[{
            "value": "Compendium.pf2e.classfeatures.POBvoXifa9HaejAg"
	},
        {
            "value": "Compendium.pf2e.classfeatures.NdeFvIXdHwKYLiUj"
        },
        {
	    "value": "Compendium.pf2e.classfeatures.u4nlOzPj2WHkIj9l"
        },
        {
            "value": "Compendium.pf2e.classfeatures.fKTewWlYgFuhl4KA"
        },
        {
            "value": "Compendium.pf2e.classfeatures.acqqlYmti8D9QJi0"
	},
        {
            "value": "Compendium.pf2e.classfeatures.FuUXyv2yBs7zRgqT"
        },
        {
            "value":"Compendium.pf2e.classfeatures.v0EjtiwdeMj8ykI0"
        }
    ],
    "allowedDrops": {
        "all": [
            "item:level:1",
	    "item:trait:druid",
	    "item:type:feature"
        ],
        "label":"level 1 druid class feature"
    }
}
```
```json
{
    "key":"GrantItem",
    "uuid":"{item|flags.pf2e.rulesSelections.druidicOrder}"
}
```

## Effect Rule Elements

While these Rule Elements can be used anywhere, just like the rest, they are usually used for temporary Effects and for technical reasons work better when used on an Effect item than with a Toggle Property.

### Temp HP

Just as the name implies this Rule element adds Temporary HP to a character the moment it is added. Many Temp HP Effects derive their value from player stats, the Rage Element is a prime example of how this can be done with the system. The first example is from the Aeon Stone (Pink Rhomboid).

TempHP
```json
{
    "key": "TempHP",
    "value": 15
}
```
```json
{
    "key": "TempHP",
    "value": "@actor.level + @actor.abilities.con.mod"
}
```

### Token Effect Icon

This will apply an effect icon to the token it is applied to.

TokenEffectIcon
```json
{
    "key": "TokenEffectIcon"
}
```

By Default the Effect Icon is the Icon of the Item/feat/Effect that carries the Rule element, to change that an additional field can be used.
```json
{
    "key": "TokenEffectIcon",
    "value": "systems/pf2e/icons/spells/all-is-one-one-is-all.jpg"
}
```

### Token Image

This rule element will change the token of an actor to the boar token that is included in the system. It is useful for Wild Shape or can be customized to set expressions on PCs per effect item.

TokenImage
```json
{
    "key": "TokenImage",
    "value": "systems/pf2e/icons/bestiary-1/boar.webp"
}
```

### Creature Size

This rule element can be used on a 2nd level enlarge spell effect to resize an actor and its token. Removing the item with this rule element will reset the size to the original token size again.

CreatureSize
```json
{
    "key": "CreatureSize",
    "value": "large"
}
```

### Effect Target

The effect target rule element will add a dropdown to the effect sheet, so you can make a selection - for example for a weapon. You can then use that for creating a dynamic selector to target an effect to a single weapon.

EffectTarget
```json
{
    "key": "EffectTarget",
    "scope": "weapon"
}
```

### Adding Actor Traits
```json
{
  "key": "ActorTraits",
  "add": ["humanoid", "human", "elf"]
}
```

### Roll Twice (Fortune or Misfortune)

You can use the RollTwice rule element to automatically set fortune or misfortune effects.

```json
{
    "key": "RollTwice",
    "keep": "higher",
    "selector": "attack-roll"
}
```

By default if the source is an effect item then the effect will auto expire after a single roll is made. This behavior can be overriden by setting `"removeAfterRoll": false` in the rule element.

## Advanced Rule Element Controls

### Auras

This rule element lets you create an aura template, which applies a specified effect to the relevant targets
```json
{
  "effects": [
    {
      "affects": "allies",
      "events": [
        "enter"
      ],
      "uuid": "Compendium.pf2e.feat-effects.Ru4BNABCZ0hUbX7S"
    }
  ],
  "key": "Aura",
  "radius": 10,
  "slug": "marshals-aura",
  "traits": [
    "emotion",
    "mental",
    "visual"
  ],
 "colors": {
    "border": "#00FF00",
    "fill": "#00FF00"
  }
}
```
This example applies to all allies when they enter the aura, and is removed when the ally leaves the aura. 

You can change `allies` to `all` or `enemies` to change who's affected (only `allies` is supported right now). You can change `enter` to `turn-start` or `turn-end` to change when the effect will be applied. You can add `"removeOnExit": false` to make the effect persist after the target leaves the aura; if you skip this field, it will default to `true`.

Traits such as `"visual"` and `"auditory"` will affect what kind of walls the aura can pass through; a visual aura can pass through a wall that permits sight but forbids sound, while an auditory aura cannot. If an aura doesn't have a trait like visual or auditory, it can't pass through that kind of wall.

### Bracket using Item Attribute

This Rule Element uses brackets that do not depend on the players level but on the carrier items level instead (In this case the Spell Effect for Heroism)
```json
{
    "key": "FlatModifier",
    "label": "Heroism",
    "selector": "saving-throw",
    "type": "status",
    "value": {
        "brackets": [
            {
                "end":5,
                "start":3,
                "value":1
            },
            {
                "end":8,
                "start":6,
                "value":2
            },
            {
                "start":9,
                "value":3
            }
        ],
        "field": "item|system.level.value"
    }
}
```

### Character stats in value formula

in a value, the @ notation can be used to query anything in an Actor or Item.
```json
{
    "key": "TempHP",
    "value": "@actor.level + @actor.abilities.con.mod"
}
```

### Bracketed Properties

"value": {"brackets":[]} can be used to edit properties that are not the value property by declaring the properties in an object under "value". This example acts as a diceNumber Property on the lowest level of the Rule ELement.
```json
{
    "key": "DamageDice",
    "predicate": {
        "all": [
            "melee",
            "power-attack"
        ]
    },
    "selector": "damage",
    "value": {
        "brackets": [
            {
                "end": 9,
                "value": {
                    "diceNumber": 1
                }
            },
            {
                "end": 17,
                "start": 10,
                "value": {
                    "diceNumber": 2
                }
            },
            {
                "start": 18,
                "value": {
                    "diceNumber": 3
                }
            }
        ]
    }
}
```

### Damage Dice override

It is possible to override damage dice properties by using an override field. In this case the Rule element will model the effect of a critical fatal d12 strike against a creature that is immune to critical damage, by increasing the number of dice by one undeclared (weapon) die and the range of the die to d12, regardless of the base damage die size.
```json
{
    "key": "DamageDice",
    "selector": "{item|_id}-damage",
    "critical": true,
    "diceNumber": 1,
    "override": {
        "dieSize": "d12"
    }
}
```

### Advanced Selectors

To edit rolls derived from an item (only strikes and damage right now) you can prepend the selector with either a "slugified" version of the name (only small letters and "-") or the ID of the item. If you place the rule on the item you can use "{item|_id}" as part of the selector, this will be translated to the items ID without the hassle to look it up and is portable between items.
```json
{
    "key": "DamageDice",
    "selector": "{item|_id}-damage",
    "diceNumber": 1,
    "dieSize": "d4",
    "damageType": "fire",
    "predicate": {
        "all": [
            "on-fire"
        ]
    },
    "label": "Ignited"
}
```
Another way to prepend the selector is to use the "slugified" name of the weapon group or the weapon name like these:
```json
{
    "key": "FlatModifier",
    "selector": "brawling-weapon-group-damage",
    "value": 1,
    "label": "Ignited"
}
```

```json
{
    "selector":"smoking-sword-damage",
    "critical":false,
    "key":"DamageDice",
    "diceNumber":1,
    "dieSize":"d6",
    "damageType":"fire",
    "label":"Stoke Flames"
}
```

### Predicate by proficiency

Some Rule Elements should only work if the character uses a specific proficiency, this can be done with brackets over "actor.system.skills.at.rank" or with predicates. An Example is the Rangers Masterful Hunter Feature.
```json
{
    "key":"MultipleAttackPenalty",
    "predicate": {
        "all": [
            "hunted-prey"
        ],
        "not": [
            "agile"
        ],
        "any": [
            "proficiency:master",
            "proficiency:legendary"
        ]
    },
    "roll-options": [
        "all"
    ],
    "selector":"attack",
    "value":-2
}
```

### Options vs. Traits for Strikes 

For Strike rules elements, you can add options, e.g. 
`"options": ["dragon-jaws"]`. Other rules elements can then target this with predicates. This is basically the same as giving a strike a trait, but it doesn't show up in the UI, which can be handy!

### Changing Degree of Success

The type can be `save`, `skill` or `attribute` (`attribute` can only take `perception` as a selector).  Adjustment has the same format as

```ts
interface PF2CheckDCModifiers {
    all?: 'one-degree-better' | 'one-degree-worse';
    criticalFailure?: 'one-degree-better' | 'one-degree-worse';
    failure?: 'one-degree-better' | 'one-degree-worse';
    success?: 'one-degree-better' | 'one-degree-worse';
    criticalSuccess?: 'one-degree-better' | 'one-degree-worse';
}
```

Example (Juggernaut Feat):  
```json
{
    "key": "AdjustDegreeOfSuccess",
    "type": "save",
    "selector": "fortitude",
    "adjustment": {
        "success": "one-degree-better"
    }
}
```
  
Example (Risky Surgery Feat):  
```json
{
    "key": "AdjustDegreeOfSuccess",
    "type": "skill",
    "selector": "medicine",
    "predicate": {
        "all": ["risky-surgery"]
    },
    "adjustment": {
        "success": "one-degree-better"
    }
}
```

### Rule Elements and Macros

Macros can fill many purposes in conjunction with Rule Elements. three of these uses are included in this guide:

Activate a Predicate using a Rule element. As written this macro and Effect will only work if the Effect is on a weapon with a base type of "greataxe".

```json
{
  "key":"FlatModifier",
  "label":"Sweep",
  "selector":"{item|_id}-attack",
  "type":"circumstance",
  "value":1,
  "predicate":{"all":["trait:sweep"]}
}
```

```js
const options = [...actor.getRollOptions(["attack"]), "trait:sweep"];
const strikeItem = (actor.system.actions ?? [])
  .filter((action) => action.type === "strike")
  .find((strike) => strike.baseItem === "greataxe");
strikeItem?.variants?.[1]?.roll(event, options);
```

A full example of how to create a fully automation integrated action macro.

The system is currently in the process of getting full action support. A supported action can be called in a macro like this:
```js
game.pf2e.actions.feint({ event });
```

Actions that have not yet gotten support or that you want to modify slightly for your game can be automated like this:

```js
const a = token.actor ?? game.user.character;
const traits = ['concentrate', 'secret'];
const options = a.getRollOptions([
  'all',
  'skill-check',
  'arcana',
  'action:recall-knowledge'
]);
options.push(...traits);
options.push('action:recall-knowledge');

PF2Check.roll(
  new PF2CheckModifier('Recall Knowledge: Arcana', a.system.skills.arc),
  {
    actor: a,
    type: 'skill-check',
    options,
    notes: a.system.skills.arc.notes,
    traits,
  },
  event
);
```

## List of valid selectors

<details id="Selector-List">
 <summary>List of valid selectors</summary>


---
all

str-based\
dex-based\
con-based\
int-based\
wis-based\
cha-based\
attack\
mundane-attack\
spell-attack\
str-attack\
dex-attack\
con-attack\
int-attack\
wis-attack\
cha-attack

damage
strike-damage
spell-damage

saving-throw\
fortitude\
reflex\
will

initiative\
perception\
class (still subject to change)\
inline-dc

ac

hp\
hp-per-level

speed\
land-speed\
burrow-speed\
climb-speed\
fly-speed\
swim-speed

skill-check\
acrobatics\
arcana\
athletics\
crafting\
deception\
diplomacy\
intimidation\
medicine\
nature\
occultism\
performance\
religion\
society\
stealth\
survival\
thievery\
lore-skill-check

spell dcs\
${tradition}-spell-dc\
spell-dc\
${ability}-based\
all\

</details>

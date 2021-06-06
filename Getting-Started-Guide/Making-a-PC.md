[[_TOC_]]

## Abilities
You can find the ability scores at the bottom of the character sheet. You need to enter the value by typing in the circled box:

![image](uploads/86c27ec9a870d029a99bf0f23f96b109/image.png)

The modifier will be automatically calculated.

## Proficiencies
Some of your proficiencies will be automatically set by adding your ancestry or class. Any proficiency from another source (like your background!), relates to a Lore skill, or that requires a choice needs to be manually set. 

There's a small box next to anything that has a proficiency. If you left click, it increases your proficiency by one step. If you right click, it decreases your proficiency by one step. Each degree of proficiency also has a different colour to make it easier to distinguish:

![image](uploads/f2a7f53e7a6bb3bb9853421e830bc423/image.png)

## Ancestries
Click on the + symbol to open a folder with all the ancestries, and drag and drop the one you want into the ancestry box. 
![image](uploads/23d4ab15cc93778e3643fc3d23a2c19e/image.png)

The ancestries will automatically set your hit points, speed, size, and add the ancestry features onto the Feats page of the character sheet. If you need to make a choice for your ancestry, you’ll need to add that manually.

### Heritages
You need to type this in on the front page.  You should also add a copy to the ‘Feats’ page - you can find the heritages in the ‘Ancestry Features’ compendium. 

The heritages (except those from the Lost Omens Ancestry Guide) should give bonuses automatically to skill rolls, saves, movement types etc. If a heritage gives you an extra feat, you’ll need to add that manually. 

## Backgrounds
Click on the + symbol to open a folder with all the backgrounds, and drag and drop the one you want into the background box. 

The skill feat from your background will be added automatically. 

## Classes
Click on the + symbol to open a folder with all the classes, and drag and drop the one you want into the class box. 

You’ll automatically get your class features added as you level up. The only exception are features where you have to decide between different options (barbarian instincts, rogue rackets, etc), in which case you need to add  the one you want. To find the class features, open the Feats tab of the compendium browser, and set the ‘feat type’ to ‘Class Features’.

You also get your hit points from your class automatically (this, plus the automatical hit points from your ancestry mean you don't need to calculate this manually), and your proficiencies will also advance as you level.

See below for information on how each class works in Foundry.  Firstly, here's some general advice on how class features and other abilities are implemented.

**Feats**

Your class and ancestry tell the character sheet what feat slots to give you. To add a feat to a category, drag it from bonus feats into the correct slot.

You can edit your class or ancestry to give more feat slots, but there's no support for e.g. getting an extra general feat from taking Versatile Heritage as a human. 

Adding a new feat slot to a class:

![image](uploads/aa550cb8666b3d54febfab51684e18be/image.png)

**Subclasses**

Many classes have a choice of subclasses at level 1 Like Rogue Racket or Witch Patron Theme. Those will be added as a class feature that lists the available choices, you can post them to chat by clicking the icon or edit them to drag out the option onto the character sheet. After that the class feature can be safely deleted or kept

![image](uploads/0d7827cf11454c386bf0349967d21d4b/image.png)

**Key Attributes**

If your class or subclass lets you pick your key attribute, you need to set it manually. 

![image](uploads/cf9ffec6df2b999b7cf68be03f87a989/image.png)

**Proficiency with a Specific Chosen Weapon**

Some classes give you proficiency with a specific weapon group that you pick, e.g. a cleric's favoured weapon, or a fighter's chosen weapon group. If your class automatically gives you proficiency with a specific weapon (e.g. for bards, rogues and wizards), you can skip this step - it's only relevant if you get to pick the type of weapon.

To add a new proficiency, go to the bottom of the Proficiencies page, and select the one you want. You can select an entire group of weapons, or a single one.

![image](uploads/8b3055bfd7cf424cc95e213e3a99e078/image.png)

## Spell Casting

Create a spellcasting entry for each type of spellcasting you have. For example, a bard will have occult spontaneous spells and focus spells. You can rename these once they’ve created.

When you create a spellcasting entry, you have to pick the magic tradition (e.g. arcane, divine, occult or primal) and the spellcasting type (prepared, spontaneous or innate).  

**Prepared Casting**

When you create a prepared casting entry, it'll be empty. Click on 'Spell Browser' to browse the list of spells (you can use the filters on the right to see a more relevant subset). Drag the spell you want into the prepared spellcasting area, and it will be entered into the character's spellbook. You need to add spell slots by editing this number:

![image](uploads/b16971eb7bab3d071efb399a8044672b/image.png)

Once you can see the spell slots, you can drag spells from the spellbook into the slots. If you drag a lower level spell into a higher level slot, it will automatically heighten it.

**Spontaneous Casting**

When you create a prepared casting entry, it'll be empty. Click on 'Spell Browser' to browse the list of spells (you can use the filters on the right to see a more relevant subset). Drag the spell you want into the prepared spellcasting area, and it will be entered into the character's repertoire. 

The blue-circled number is the number of remaining spell slots, and the red-circled number is the total number of spell slots for that level. The yellow -circled symbol will refresh your spell slots, and the 'Cast' button will use a slot up.

![image](uploads/51ee76ffbd9f7b0d83ca87c8b3065e83/image.png)

If you're a spontaneous caster, you can drag spells from the compendium into your repertoire. When you drag them, they'll only go into their basic level (e.g. Acid Arrow must be 2nd level). Once it's in your repertoire, you can drag it into a new level and everything will update automatically. 

To make a spell your signature spell, press the star icon. A copy of the spell will be added at each level, and if you cast from that level, the correct values will be used. The same description is shared across all the versions of the signature spell if you want to add any notes:

![image](uploads/bfd3ce774ff186e5af726624c0682fe0/image.png)

**Focus Spells**
To set up focus spells, you pick that from the magic tradition menu, and the type is largely irrelevant.

![image](uploads/251a82b93bfc375acb12471328657def/image.png)

Once you have a focus spellcasting entry, the red circled part tracks your current focus points. To increase your number of points, type into the green circled box.

![image](uploads/c4b1f3b76c6f80fa831fdc73b8baf43c/image.png)

**Multi-Action Spells**

For multiple action spells, it can be easier to add rollable buttons to the spell text, like this:

![image](uploads/a7faace27deacf3a2df3aa9d055b8399/image.png)

To get these buttons, edit the spell and type:

![image](uploads/21e00390f0b12862b7095742e8595e08/image.png)

**Heightening**

Most damage and healing spells will heighten automatically. The exceptions are spells that heighten with unusual patterns - like the Acid Splash cantrip. You need to manually update the information for these spells.

## Class guide 
This covers the unique features of each class - see above for general advice on spellcasting etc. 

### Alchemist
This is probably the least-supported class right now. Some class feats have been automated, but there's no in-built formula book or ability to track infused reagents.

**Infused Reagents**

Create a consumable item called “Infused Reagents”. Set the carried bulk to ‘Light’ and untick ‘Auto Destroy’ on the Details tab.

![image](uploads/7f33dca99a9d22dd6c3d63b0848152e5/image.png)

**Infused Items**

There’s several options available. This guide describes one option - if this doesn’t work for you, come ask in the Discord for other options.

Create a folder in the items directory. Add each alchemical item the PC can create into this folder, and add (Infused) to the name. Give the alchemist PC ownership of the folder. They can drag items from this folder into their character sheet when they create an infused item. 

**Formula Book**

There are a couple of options to track your known formulae. One option is a journal page, and another is to edit the 'formula book (blank)' item. You can drag an alchemical item into the journal/item description in edit mode, and Foundry will create a link automatically.

**Bombs**

Bomb splash damage is added into the main damage of the bomb. 

### Bard
The bard features, feats and focus spells have been automated. 

**Inspire Courage**

Inspire Courage has a link to an effect within the spell description. 

### Barbarian
You need to manually add the instinct - make sure to add a specific instinct for animal or dragon, rather than the general one (e.g. you want Ape Animal Instinct, not Animal Instinct). 

**Rage**

Once you have your instinct, applying the Rage effect (which you can find in the Rage action on your sheet) will add all the correct bonuses.

The rage effects won't apply Clumsy. You can either do that manually, or use the wiki from this 
[page](https://gitlab.com/hooking/foundry-vtt---pathfinder-2e/-/wikis/Quickstart-guide-for-rule-elements#rule-elements-and-macros).

### Champion
The champion features, feats and focus spells have been automated. 

**Champion Reactions**

The reactions for good champions need to be handled manually, but the damage bonuses from the evil champion reactions are handled via two toggles (one for evil damage, and one for negative damage).

**Lay on Hands and Touch of Corruption**

There are two versions of each of these spells, one that does healing and one that damage. 

**Divine Ally (Blade)**

Blade Ally lets you have more property runes than normal, and so there's a series of Effects for the blade ally runes. You need to set the target of the effect to your chosen weapon:

![image](uploads/1943cca70a6b5a5c81bec11b1fa0e3f6/image.png)

### Cleric
**Doctrine**

Foundry will automatically give you a generic doctrine at the relevant levels. You need to manually drag in the correct warpriest or cloistered cleric version - these are linked to from the generic doctrine

**Divine Font**

The best way to track this is to make a divine spontaneous spellcasting entry with heal and/or harm in it.

**Divine Spells**

You can drag every single divine spell into your cleric's prepared spellbook, but it's probably easier to just drag the spells in that they regularly prepare.

### Druid
**Animal/Dinosaur/Whatever Form Spells**

All of the form spells (except Dragon Form, which is in the next release) are included in the Spell Effect compendium.

When you use a form spell, you are allowed to use your own attack modifier instead of the spells. If you use your own modifier, you can benefit from item bonuses - however, any potency runes on a Handwrap of Mighty Blows won't apply at all when using the form spells. 

The effects included with the system don't change the token's artwork when you shapeshift. This is fairly easy to do - we just don't have the artwork. Have a look at the rules element [page](https://gitlab.com/hooking/foundry-vtt---pathfinder-2e/-/wikis/Quickstart-guide-for-rule-elements#token-image) for details on how to do this. 

**Wild Shape Focus Spell**

If you add the Wild Shape focus spell, you get a toggle to activate a +2 status bonus to attack rolls. This should only be turned on if you're using your own attack modifier with the Wild Shape spell. The current version of the bonus isn't clever, and so will apply to any attack roll you make, regardless of what attack modifier you're using. Make sure to only tick the toggle when you're using your attack modifier!

Here's some more advice on setting this up correctly:

If your attack proficiency is **lower** than the form spell's (even with the +2 status bonus from Wild Shape), you can use the strike applied by the form spell. Don't tick the 'Use your own attack...' box!

If your attack proficiency is **higher** than the spell's, tick the 'Use your own attack...' toggle. When you attack, use the strike button from the spell. Foundry will automatically apply your proficiency bonus (because it's higher than the spell's), and you'll get the +2 status bonus as well.

If your attack proficiency is **one lower** than the spell's, things are a bit more complicated. You need to tick the 'Use your own attack...' toggle, and then manually select the correct proficiency when making the strike: 

![image](uploads/16d72cb1dedd5ee7302f17e7aa8b8074/image.png)

This will give you the correct result, i.e. a +1 bonus compared to using the spell's attack value. 

**Handwraps of Mighty Blows and Wild Shape**

Getting the Handwraps of Mighty Blows to affect the wild shape is a bit tricky. You should **only do this if you're going to use your own proficiency instead of the spell's bonus**, as otherwise you'll end up gaining a bonus that you shouldn't. 

Firstly, you need to enable the Advanced Rules UI from the game setting menu:

![image](uploads/05862386c27203d4e53cf19685c2271e/image.png)

Then, go to the Handwraps item and go to the Rules tab. Click "New Rule Element", and copy and paste the following text to add a +1 potency rune:
`{"key":"PF2E.RuleElement.WeaponPotency","predicate":{"all":["polymorph"]},"selector":"attack","value":1}`

It should end up looking like this

![image](uploads/5a6fe52b531be0f2cd9435486eff1faa/image.png)

When you get a better potency rune, change the '1' to '2' or '3'. 

When you attack in Wild Shape, you need to select the toggle to use your own bonus, and manually change the proficiency:

![image](uploads/dbba698083f833fc3d2281672ac8b22e/image.png)

At some point, this will hopefully become a bit smoother!  

**Primal Spells**

You can drag every single primal spell into your druid's prepared spellbook, but it's probably easier to just drag the spells in that they regularly prepare.

### Fighter

All of the fighter feats that can be automated, have been. 

**Combat Flexibility**

There's no specific automation for this class feature. The best solution is to put the extra feats into the 'bonus feats' part of the character sheet, perhaps with a note in the feat title to indicate the source. 

![image](uploads/c603a8b036322866996b24e6add4f9f7/image.png)

**Fighter Weapon Mastery and Weapon Legend**

You need to set the chosen weapon group manually by pressing the 'Add' button next to combat proficiencies:

![image](uploads/1f953c79d52b8312cbe9008d9a8fe913/image.png)

This will give you master proficiency in all weapons of that group, instead of only simple and martial weapons. If you need to be specific about having lower proficiency with advanced weapons of that type, you'll need to select the specific weapon groups individually. 

### Investigator

**Devise a Stratagem**

If you tick the 'Devise a Stratagem' toggle on the action page, your attack roll will use Intelligence instead of Strength or Dexterity, and the damage from Strategic Strike will be applied. 

There isn't a great way to model the 'roll before, and then decide what to do' - the best advice is to toggle Devise a Stratagem, roll the attack, and then use that to decide what to do. If you attack the same target, you can keep that attack roll (and if you press damage, it'll apply strategic strike). If you want to attack someone else, untick Devise a Stratagem to lose the Investigator bonuses. 

### Monk
**Stances**

The feats that give access to stances have links to the effects.

**Mountain Stance**

Due to the unique way Mountain Stance works (an item bonus that stacks with some, but not all, other item bonuses), you need to use a macro.  If you search in the 'PF2e Macros' compendium, there's one for Mountain Stance. Use this instead of anything else!

**Monastic Weaponry**

You need to set the chosen weapon groups manually by pressing the 'Add' button next to combat proficiencies:

![image](uploads/1f953c79d52b8312cbe9008d9a8fe913/image.png)

You can either add all of the monk weapons one-by-one, or just the ones you use regularly. 

**Handwraps of Mighty Blows and Monk Stances**

Getting the Handwraps of Mighty Blows to affect the monk stance attacks is a bit tricky. Firstly, you need to enable the Advanced Rules UI from the game setting menu:

![image](uploads/05862386c27203d4e53cf19685c2271e/image.png)

Then, go to the Handwraps item and go to the Rules tab. Click "New Rule Element", and copy and paste the following text to add a +1 potency rune:
`{"key":"PF2E.RuleElement.WeaponPotency","predicate":{"all":["unarmed"]},"selector":"attack","value":1}`

To add a striking rune, press 'New Rule element' a second time, and copy and paste this in:
`{"key":"PF2E.RuleElement.Striking","predicate":{"all":["unarmed"]},"selector":"damage","value":1}`

It should end up looking like this

![image](uploads/c0877f61e089f7cb8d244afc7526412d/image.png)

When you get better runes, change the '1' to '2' or '3'. You can't do property runes this way.

### Oracle
** Mysteries and Curses **

Each mystery has a separate effect for its minor, moderate and major curse. You need to apply the correct level of curse, and remove any other levels - e.g. if you activate your Moderate Curse, you should remove the Minor Curse. You probably want to drag the curse effects for your mystery to the action bar for easy access.

Each curse has a short summary at the end about which effects are automated, and which ones aren't.

### Ranger
**Hunt Prey**

Hunt Prey adds a toggle on the action page. Tick it to indicate you're after your hunted prey, and it will apply your hunter's edge bonuses.

### Rogue
**Sneak Attack**

Tick the ‘target is flat-footed’ button to correctly apply sneak attack damage. You can also drag the toggle to the hotbar at the bottom of the screen to create a button to turn this on and off without opening the sheet.

**Rackets & Attributes**

Remember to set the key attribute for your racket.

**Thief Racket**

To get the ability to use Dexterity for damage rolls, you must have the Thief racket. It also can't be renamed, as it's hardcoded into the system. 

**Ruffian Racket**
Sneak attack doesn't work with simple weapons automatically. To make it work, you need to add the following rules element to every simple weapon your rogue uses (see the monk section above on how to turn on rules elements). Copy and paste:
`{"category":"precision","dieSize":"d6","key":"PF2E.RuleElement.DamageDice","predicate":{"all":["target:flatFooted"]},"selector":"{item|_id}-damage","value":{"brackets":[{"end":4,"value":{"diceNumber":1}},{"end":10,"start":5,"value":{"diceNumber":2}},{"end":16,"start":11,"value":{"diceNumber":3}},{"start":17,"value":{"diceNumber":4}}]},"label":"Sneak Attack"}`

![image](uploads/627b2d1c6b8018a9d5ba3b2e3a91b5ba/image.png)

### Swashbuckler
**Panache**

There are two ways you can use to track Panache. Firstly, there's a toggle on the character sheet. If you'd also like to have an icon on your character to help remember, you can use the Effect: Panache that's linked in the Panache class feature. You may want to drag the effect onto the hotbar to create a button.  When you add or remove the effect, it's the same as ticking or unticking the toggle box.

When you have panache, all the relevant bonuses should be automatically applied.

**Finisher**

If you want to make a finishing strike, tick the 'Finisher' toggle.

### Sorcerer
**Blood Magic**

There are links to blood magic effects in the class feature.

### Witch

### Wizard

## Animals Companions and Familiars

### Animal companions
For now, create a PC sheet. This will be updated when the animal companion sheet is added.

Alternatively, there's a module called PF2 Animal Companion Compendia, which works really nicely. This adds new compendia with ancestries and features, which you can add to a PC sheet to create your animal companion.

### Familiars
Use the familiar character sheet, and set the familiar's master from that sheet.

There's a compendium called "familiar abilities" which has all of the familiar-only abilities. Drag and drop these onto the familiar sheet. The master abilities aren't automated yet, and you'll need to track those manually.

## Actions

There's a compendium called "Actions", which has a description of each action. Drag and drop the ones you want onto your character sheet.

some of these actions have links to 'action macros'. The links look like this:

![image](uploads/ce953e72adeb986e20e2f037794f16e1/image.png)

The action macros will take into account any effects that are specific to that action. For example, the Long Jump macro will make an Athletics roll and apply any bonuses that are specific to long jumps.  

You can also find the action macros in the 'Action Macro' compendium.  If you use Token Action HUD, you can add them into the utility category for easy access.

## Temporary Bonuses (aka Effects)

Temporary enhancements to characters are handled in the same way, regardless of the source (an item, a spell, a feat, a class feature, or whatever), using what’s called an ‘Effect'. They all look something like this, and all work in basically the same way:

![image](uploads/ccca162911b3005110a9337595a5f486/image.png)

**Adding an Effect**

Effects are listed in the source (e.g. the spell or feat that gives you them). You can either drag the effect onto the macro hotbar at the bottom of the screen, which creates a button you can press to activate or deactivate the effect. Or, you can send the feat/spell/whatever into the chat log (by pressing the icon image), and drag the effect onto your token or character sheet to apply it to that character. 

**Adjusting an Effect**

Some effects (like Magic Weapon) will need you to select the specific target. You might also need to adjust the level of the effect for a heightened spell. To do this, after you've added the effect to a PC, go to the Effects tab, and click on the edit button:

![image](uploads/d38ee01f181bb0d8398bd11ade5a2918/image.png)

You can adjust the effect's level, duration and target (if applicable) from here:

![image](uploads/54b24f69c95694cc08b7e875956d8ae7/image.png)

**Removing an Effect**

When you want to remove the effect, you can either delete it from the Effects tab on the character sheet, or by right clicking on the token buff bar on the right-hand side of the screen:

![image](uploads/3a14bfcfa1f4fd350451b38b0fb47997/image.png)

**Durations**

If an effect has a duration, it will show up as expired when that duration has passed. You can use the clock in Foundry to advance time, or the combat tracker - when you go to a new round, the duration of all effects will decrease. Here's how to access the clock:

![image](uploads/0397aa6dbe2af7e9e3030c4d5e4d9030/image.png)

If an effect says it's expired, it stops applying any bonuses. You can either leave the expired effects in place, or delete them to tidy things up.

**Making Your Own Effects**

Making your own effects is easy - have a look at [the quickstart guide for rule elements](Going-Deeper-Topics/Quickstart-guide-for-rule-elements) for more details!

## Equipment
Most items that give bonuses should work automatically, so long as you have worn or invested them. 

### Scrolls & Wands
To create a scroll or wand, drag and drop a spell into inventory!

### Staves and Wands
The best way to track staves and wands is to create a new spellcasting entry, one called 'Wands' (which can list all of your wands), and one for your staff. You can't track the charges in a staff correctly, and will need to do that by hand.

### Invested Items
If you click the star icon, it'll track it as an invested item, and also start to apply its effects. 

![image](uploads/d0d6cf3005147a1daf4ebaec593f9ec4/image.png)

### Unidentified Items
See the NPC page for advice on setting up a loot actor with mystified/unidentified items.

### Weapon and Armor Runes
You can apply weapon and armor runes from the 'Details' tab of the item

![image](uploads/5b5668578fb23309fd1efba948f3ad7a/image.png)

## Levelling Up
You can alter your character's level in the top right corner of the sheet. The following things will be handled automatically:
* HP increase
* Class features (unless they're one you have to select from a list)
* New feat slots
* Proficiency increases (unless they're from a feat that says something like "When your proficiency with simple weapons advances, advance your proficiency with this weapon too").

You need to do the rest manually:
* Add spells and spell slots 
* Alter your abilities if you get a boost
* Add feats into your new slots
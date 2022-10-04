## Abilities
You can find the ability scores at the bottom of the character sheet. You need to enter the value by typing in the circled box:

![image](uploads/86c27ec9a870d029a99bf0f23f96b109/image.png)

The modifier will be automatically calculated.

## Proficiencies
Some of your proficiencies will be automatically set by adding your ancestry and heritage, background, class or deity. 

You need to manually set proficiences for Lore skills, or where you need to make a choice (like a Fighter deciding between Acrobatics and Athletics. 

To set a proficiency, click on 'Untrained' and select the correct training level from the drop down:

![image](uploads/d3af5a2e39e7e6a858933cdcdf7ab61a/image.png)

## Ancestries
Click on the + symbol to open a folder with all the ancestries, and drag and drop the one you want into the ancestry box. 

![image](uploads/23d4ab15cc93778e3643fc3d23a2c19e/image.png)

The ancestries will automatically set your hit points, speed, size, and add the ancestry features onto the Feats page of the character sheet. If you need to make a choice for your ancestry, you’ll need to add that manually.

### Heritages
Click on the + symbol to open a folder with all the heritages, and drag and drop the one you want into the heritage box. 

Heritages will automatically give you any relevant skills, feats, and actions.

## Backgrounds
Click on the + symbol to open a folder with all the backgrounds, and drag and drop the one you want into the background box. 

The skill feat and trained skill (except the Lore skill!) from your background will be added automatically. 

## Classes
Click on the + symbol to open a folder with all the classes, and drag and drop the one you want into the class box. 

You’ll automatically get your class features added as you level up. 

You also get your hit points from your class automatically (this, plus the automatic hit points from your ancestry mean you don't need to calculate this manually), and your proficiencies will also advance as you level.

See below for information on how each class works in Foundry.  Firstly, here's some general advice on how class features and other abilities are implemented.

**Key Attributes**

If your class or subclass lets you pick your key attribute, you need to set it manually. 

![image](uploads/cf9ffec6df2b999b7cf68be03f87a989/image.png)

## Spell Casting

Create a spellcasting entry for each type of spellcasting you have. For example, a bard will have occult spontaneous spells and focus spells. You can rename these once they’ve created.

When you create a spellcasting entry, you have to pick the spellcasting type (prepared, spontaneous, innate, focus, or ritual), the magic tradition (arcane, divine, occult or primal), and the spell ability. If you select prepared, you can also choose to be a flexible prepared caster.

All spellcasting entries will start empty. To add spells to a spellcasting entry, click on the magnifying glass and drag the spell you want onto the sheet into the appropriately levelled slot:

![image](uploads/a7c60b5d1fe6786a7d6ab7edfa15236e/image.png)

The spell browser will be automatically filtered to e.g. show 1st level arcane spells only.

To cast a spell, press the cast button. The spell will appear in the chat log, and the number of uses per day will go down by 1 except for cantrips.

![image](uploads/9957e8f63a372ab598701c077ebd1712/image.png)]

You can also click on the spell's icon to send it to chat without casting it.

**Innate Casting**

To increase the uses per day of an innate spell, type into the right-most tiny box. Press the refresh icon to recover any expended uses.

![image](uploads/f21b6af3aa77c24bc36eb2c8740cde56/image.png)

**Prepared Casting**

Prepared casters put their known spells into a spellbook. To open the spellbook, click here:
<img width="375" alt="image" src="https://user-images.githubusercontent.com/63457907/173350763-9ea4c274-1412-4d8d-b336-3a218e2f5425.png">

To add spells to the spellbook, click on "Open Spell Browser" and drag and drop the spells you know into the spellbook. 

As well as adding spells to your preparation shortlist, you need to set your spell slots for each spell level:

<img width="370" alt="image" src="https://user-images.githubusercontent.com/63457907/173351311-5b354a8e-d8fc-4283-875b-4c1bd25de081.png">

To prepare your spells, drag from the spellbook into the relevant slot. To heighten a spell, drag it from the spellbook into a higher level slot.

**Spontaneous Casting**

To increase the uses per day of a spontaneous spell, type into the right-most tiny box. Press the refresh icon to recover any expended uses.

![image](uploads/f21b6af3aa77c24bc36eb2c8740cde56/image.png)

you can drag spells onto a higher level slot if you learn them as a heightened spell.

To make a spell your signature spell, press the star icon. A copy of the spell will be added at each level, and if you cast from that level, the correct values will be used. The same description is shared across all the versions of the signature spell if you want to add any notes:

![image](uploads/bfd3ce774ff186e5af726624c0682fe0/image.png)

**Focus Spells**

Once you have a focus spellcasting entry, the number in the blue circle will show the size of your focus pool. As you acquire new class features and feats, it will increase.

![image](uploads/c4b1f3b76c6f80fa831fdc73b8baf43c/image.png)

As you cast focus spells, you'll automatically spend focus points. Click the empty circle when you refocus.

![image](uploads/0c5091ed61cba24796761968e661e3e5/image.png)

When you add a new focus spell, you can use the Class filter to help narrow the search. To find focus cantrips, make sure to select 'cantrip' as well as 'focus'

![image](uploads/458f4ef71b4e41f181f42049137ec3fa/image.png)

**Setting up Spellcasting Summary**
1. Determine the Type, Tradition and Ability for your character by looking at the Class info
2. Create the appropriate type of Spellcasting Entry
3. For each spell level, add the number of spell slots available
4. Drag spells from Compendium into the entry
5. If you have type as "Prepared" these will populate your Spellbook
5a. You then have to drag from your Spellbook into the actual slots to be able to cast them
6. If you have type as "Spontaneous" it will auto-populate your spell slots
7. Rinse and repeat for the different types of spellcasting entry your character might have
8. To clean up the window, close your spellbook for each Spellcasting entry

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
Navigate to the Crafting tab to manage your reagents and infused items. Firstly, you need to add some formulae to 'Known Formulas' by pressing "Open Inventory Browser":

![image](uploads/f796fb7e7b4b84c97f66958828222192/image.png)

The browser will show all consumable items - use the filters on the left to narrow down the options, and then drag and drop into 'Known Formulas'. Bombs are classified as weapons, rather than consumables and so you'll need to adjust the filters to see them.

**Advanced Alchemy**

Drag the formulas you want to create in the morning here:

![image](uploads/2f28e932db36e56464955fc3ab9357cf/image.png)

Use the + and - to adjust how many of each item you want, and the stars to track signature items. The reagent cost box shows you the total cost in terms of infused reagents. Once you're done, press "Complete Daily Crafting" and you'll expend the correct number of infused reagents and create temporary items in your inventory:

![image](uploads/f19b201755b96c803017895d88531328/image.png)

**Quick Alchemy**

Tick the ticky box, and then press the little hammer symbol for the relevant item:

![image](uploads/b56fc06b7a7c58c788e1c12ade37ab5b/image.png)

**Bombs**

Bomb splash damage is added into the main damage of the bomb. 

### Bard
The bard features, feats and focus spells have been automated, but you need to add the individual focus spells manually. To apply buffs like Inspire Courage to your allies, get their players to drag and drop the spell effect from the spell's description onto their PC token.

### Barbarian

**Rage**

Once you have your instinct, applying the Rage effect (which you can find in the Rage action on your sheet) will add all the correct bonuses.

**Giant Instinct Weapon**

All weapons are medium sized by default. To increase the weapon size (and get the benefits of your Rage!), click here:

![image](uploads/678349f7416e132d51174bdc20baea89/image.png)

The rage for a giant instinct barbarian won't apply Clumsy automatically, and so you'll need to do that manually.

### Champion

**Champion Reactions**

You need to manually assign the reaction type for your type of champion. The effects of the good champion reactions need to be handled manually, but the damage bonuses from the evil champion reactions are handled via two toggles (one for evil damage, and one for negative damage).

**Lay on Hands and Touch of Corruption**

There are two versions of each of these spells, one that does healing and one that damage. 

**Divine Ally (Blade)**

Blade Ally lets you have more property runes than normal, and so there's a series of Effects for the blade ally runes. When you apply the rune, you'll be prompted to select a weapon.

### Cleric

**Divine Font**

The best way to track this is to make a divine spontaneous spellcasting entry with heal and/or harm in it.

**Divine Spells**

You can drag every single divine spell into your cleric's prepared spellbook, but it's probably easier to just drag the spells in that they regularly prepare.

### Druid

**Animal/Dinosaur/Whatever Form Spells**

All of the form spells are included in the Spell Effect compendium.

When you use a form spell, you are allowed to use your own attack modifier instead of the spells. If you use your own modifier, you can benefit from item bonuses - however, any potency runes on a Handwrap of Mighty Blows won't apply at all when using the form spells. 

The effects included with the system don't change the token's artwork when you shapeshift. This is fairly easy to do - we just don't have the artwork. Have a look at the rules element [page](https://gitlab.com/hooking/foundry-vtt---pathfinder-2e/-/wikis/Quickstart-guide-for-rule-elements#token-image) for details on how to do this. 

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

**Combat Flexibility**

There's no specific automation for this class feature. The best solution is to put the extra feats into the 'bonus feats' part of the character sheet, perhaps with a note in the feat title to indicate the source. 

![image](uploads/c603a8b036322866996b24e6add4f9f7/image.png)

### Gunslinger

Once you've selected your Way, you need to add the actions it grants manually. 

### Inventor

Inventors are hard to automate at present, as you can't modify items in the required way. For now, here's some advice on how to automate them. You can use [rules elements](https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements) to do more automation - please come and ask in the Community Discord if you need help with this!

**Overdrive**

There is a [macro to automate the rolls and apply effects for Overdrive](https://gitlab.com/symonsch/my-foundryvtt-macros/-/blob/main/PF2e/Contributions%20by%20others/Overdrive.js). It is also included in pf2e workbench under Symon-provided macros.

**Innovation Malfunctions (Unstable action failures)**

There is no automated way to track when your innovation malfunctions. An easy way to track it is to create an effect you can drag on or toggle when you fail the Unstable roll. You can use the Overdrive icon for it as it is not really used for anything else and looks cool (systems/pf2e/icons/features/classes/overdrive.webp).

**Innovations**

Innovations aren't automated. You'll need to create the relevant item manually. You can add many automatic effects (e.g. the bonuses from Muscular Exoskeleton) using rules elements, or add traits to help remind you of an ability (e.g. versatile).

**Armor Innovation**

This needs to be created manually. Start with Chain Mail (if you have Power Suit) or Leather Armor (if you have Subterfuge Suit). Rename the item, remove the Flexible and Noisy traits, and change the group to Composite.

Here's an example rule element to automate Otherworldly Protection (replace the type with the correct damage type):
`{
  "key": "Resistance",
  "type": "evil",
  "value": "3 + max(1,floor(@actor.level/2))"
}`

For Speed Boosters, you need to add both of these rule elements:
`{
  "key": "FlatModifier",
  "selector": "speed",
  "type": "status",
  "value": 5
}`
and
`{
  "key": "FlatModifier",
  "label": "Speed Boosters",
  "selector": "speed",
  "type": "status",
  "value": 10,
  "predicate": {
    "any": [
      "self:effect:overdrive-success",
      "self:effect:overdrive-critical-success"
    ]
  }
}`

And for Subtle Dampeners, you need to add these rule elements:
`{
    "key": "AdjustModifier",
    "mode": "override",
    "selector": "stealth",
    "slug": "subtle-dampeners",
    "value": 2,
    "predicate": {
        "all": [{
            "gte": ["skill:ste:rank", 3]
        }]
    }
}`
and
`{
    "key": "AdjustModifier",
    "mode": "override",
    "selector": "stealth",
    "slug": "subtle-dampeners",
    "value": 2,
    "predicate": {
        "all": [{
            "gte": ["skill:ste:rank", 3]
        }]
    }
}`

If you take the Heavy Armor modification you will need to change the stats appropriately and add the Bulwark trait.

**Weapon Innovation**

For weapon innovations, pick the weapon as your base weapon. Modifications will have to be applied manually either by modifying the weapon stats (e.g. damage dice), or traits (e.g. versatile). You may need to have multiple weapons to track modular type modifications or Dual-Form Weapon.

**Construct Innovation**

Construct modifications will need to be tracked manually, see notes in Armor and Weapon Innovation above for ideas. For Construct companions use the [PF2e Companion Compendia](https://github.com/TikaelSol/PF2e-Animal-Companions) module.

### Investigator

**Devise a Stratagem**

If you tick the 'Devise a Stratagem' toggle on the action page, your attack roll will use Intelligence instead of Strength or Dexterity, and the damage from Strategic Strike will be applied. 

There isn't a great way to model the 'roll before, and then decide what to do' - the best advice is to toggle Devise a Stratagem, roll the attack, and then use that to decide what to do. If you attack the same target, you can keep that attack roll (and if you press damage, it'll apply strategic strike). If you want to attack someone else, untick Devise a Stratagem to lose the Investigator bonuses. 

### Magus

**Spellstrike**

Spellstrike isn't automated - you'll need to select the appropriate damage or critical effect based on the result of your strike.

### Monk
**Stances**

The feats that give access to stances have links to the effects.

### Oracle
**Mysteries and Curses**

When you apply a curse effect, you can select the level of the curse. When your curse increases, apply the curse again and select the next level. Remove each level of the curse when it goes down. 

Each curse has a short summary at the end about which effects are automated, and which ones aren't.

### Ranger
**Hunt Prey**

Hunt Prey adds a toggle on the action page. Tick it to indicate you're after your hunted prey, and it will apply your hunter's edge bonuses. 

### Rogue
**Sneak Attack**

If the target is flanked or flat-footed, this will automatically apply. If you need to trigger sneak attack manually, press the ‘enable abilities that require a flat-footed target’ button. You can also drag the toggle to the hotbar at the bottom of the screen to create a button to turn this on and off without opening the sheet.

**Rackets & Attributes**

Remember to set the key attribute for your racket.

### Sorcerer
**Blood Magic**

There are links to blood magic effects in the class feature.

### Summoner
**Eidolon**

There's no specific sheet for an eidolon (yet!). The best solution is to use the [PF2e Companion Compendia](https://github.com/TikaelSol/PF2e-Animal-Companions) module. Set the eidolon's HP to zero, and apply all damage taken by the summoner or eidolon to the summoner's HP.

### Swashbuckler
**Panache**

You can track panache using the Effect: Panache that's linked in the Panache class feature. You may want to drag the effect onto the hotbar to create a button.  When you have panache, all the relevant bonuses should be automatically applied.

**Finisher**

If you want to make a finishing strike, tick the 'Finisher' toggle.

### Witch
See the sections on spellcasting and familiars.

### Wizard
**Drain Bonded Item**
There's no way in the system to track this ability at present.

## Animals Companions and Familiars

### Animal companions
For now, create a PC sheet and the [PF2e Companion Compendia](https://github.com/TikaelSol/PF2e-Animal-Companions) module.

Alternatively, there's a module called PF2 Animal Companion Compendia, which works really nicely. This adds new compendia with ancestries and features, which you can add to a PC sheet to create your animal companion.

### Familiars
Use the familiar character sheet, and set the familiar's master from that sheet.

There's a compendium called "familiar abilities" which has all of the familiar and master abilities. Drag and drop these onto the familiar sheet.

## Actions

There's a compendium called "Actions", which has a description of each action. Drag and drop the ones you want onto your character sheet.

Some of these actions have links to 'action macros'. The links look like this:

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

## Crafting
Navigate to the Crafting tab. Add some formulae to 'Known Formulas' by pressing "Open Inventory Browser":

![image](uploads/0093b7095290fe09026c5bf7eadfdf5b/image.png)

The browser will show all consumable items - use the filters on the left to narrow down the options, and then drag and drop into 'Known Formulas'. Bombs are classified as weapons, rather than consumables and so you'll need to adjust the filters to see them.

To craft an item, press the hammer icon. The PC will make a Crafting roll, and if they succeed, a copy of the item will be created. 

![image](uploads/0e7babbd22abe371734583ad683062e2/image.png)

If you select 'Free Crafting', there's no roll - the item is automatically added into your inventory.

## Equipment
Most items that give bonuses should work automatically, so long as you have worn or invested them:

![image](uploads/749526672278d52884df87ddb48fd957/image.png)

## Weapons
When you add a weapon, it's sheathed by default. You need to Draw it from the action tab to be able to use it. If the weapon can be wielded in one or two hands, you can draw it either way:

![image](uploads/62456397e52f578c4a7de98ab72b7d73/image.png)

Pressing drop won't actually remove the item from your inventory, and adds an options to pick it up:

![image](uploads/13cf7b20872fb361a27d011e2bb17844/image.png)

To be able to use a ranged weapon, you need to add the appropriate type of ammo:

![image](uploads/ef9bccffb5faf93024c7c8883a81863a/image.png)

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

## Hiding Bits of the Character Sheet
You can hide un-needed tabs from here:

![image](uploads/4bfdbadfd2867a44c9785018384b7389/image.png)

## Leveling Up
You can alter your character's level in the top right corner of the sheet. The following things will be handled automatically:
* HP increase
* Class features
* New feat slots
* Proficiency increases

You need to do the rest manually:
* Add spells and spell slots 
* Alter your abilities if you get a boost
* Add feats into your new slots

## Dual Class PCs
There's a setting the GM can enable to allow for dual class PCs, but it only adds extra feat slots. To make it work more smoothly, you should do the following:
* Import both classes into your world. Look at the Details tab, and decide which one to use as the main class - probably the one with the most features.
* Add the second class's features onto the main class by dragging and dropping from the Class Features compendium (you might find the Quick Insert module really handy here)
* Add a [roll option rules element](https://gitlab.com/hooking/foundry-vtt---pathfinder-2e/-/wikis/Going-Deeper-Topics/Quickstart-guide-for-rule-elements#rolloption) to the main class which has the name of the second class. This will allow features like Sneak Attack to work properly, as otherwise Foundry won't realise that you also have this class. An example of the roll option rules element would be - just replace `rogue` with the name of the second class:
`{
    "key": "RollOption",
    "domain": "all",
    "option": "class:rogue"
}
`
* Add the upgraded main class onto the PC sheet as normal.

A style guide to help with data entry.

## General Principles 

When this page talks about items, it's using the Foundry definition - so equipment, spells, feats, effects, individual monster abilities are all items.

### Cross-linking

The first time that a spell, feat, condition, item (or basically anything that's in a compendium) is mentioned in an item, it should be linked by dragging and dropping. If necessary, you can edit the label of the cross-reference to make it more grammatically correct.

If the same item is referenced again, it shouldn't be linked. The exception is for conditions with numerical values, where you should cross-link every unique numerical value.

The exception is for the most basic actions like Strike, Stride, Step and so on. Ever cross-link makes the text slightly less readable. We have to assume a certain baseline level of knowledge about the most common actions. Specific actions (e.g. Trip, Grapple) should be linked, as most people probably won't remember offhand what the critical success damage from a trip is. 

### In-line Rollable Buttons

Rollable buttons are very useful for any rolled value (e.g. 'breath weapon recharges in 1d4 rounds') or value that's handy to output to chat (e.g. 'the monster heals 10 hit points after using this ability'). 

The correct syntax is: `[[/r 1d6 #fire]] fire damage` for 1d6 fire damage. For other damage types, substitute the relevant type. If there's no damage type, use `[[/r 1d6]] damage`.
If the number isn't a damage value, use something like `[[/r 1d4 #rounds]] rounds` or equivalent.

### Formatting

Paizo's text is sometimes very compressed, as they have to worry about fitting things onto physical pages of printed text. We don't have that problem, and so extra line breaks and formatting can (and should!) be added to aid readability. For example, look at our version of Animal Form versus the pdf:

![image](uploads/f2bd454c2aec09ca5782e2364e048261/image.png)

![image](uploads/62adccefaf8dbf02d9f9a3dcdd18d374/image.png)

#### Action Symbols

Use the in-build font style for action symbols (make sure the text isn't set to bold, as otherwise they're hard to read). If you're updating an older item, the action symbols will be in a different font style that doesn't fit as well within the lines - and so they should be replaced with the new version.

#### Bold and Italic

We generally follow Paizo's lead here:

![image](uploads/bef6abbc33b7d7e84d7bf4103b567ecc/image.png)

The exception is italicising compendium links. It's already very clear if something is a cross-reference to a compendium item, and so that doesn't need to be italicised as well.

## Bestiaries

### Abbreviated Abilities

Paizo sometimes saves space by saying an ability is identical to that of another monster. We don't have to worry as much about space, and so always copy and paste the full text in.

### Bestiary Ability Glossary

There's a compendium with this name which contains commonly-used monster abilities. If you're editing the monster with an ability from here, add a fresh copy onto the monster.

### Attack Effects

If an attack has a secondary effect (e.g. Grab), it should be linked into the attack. Make sure to add a copy of the ability to the monster, and then it'll turn up in the chatlog when the GM uses that attack!

![image](uploads/8a955819cefc3d45a956e1a76f8c97f8/image.png)

For this monster, a passive ability called 1d6 persistent poison damage has been created:

![image](uploads/04456567137ba99393b03208aeb7ca64/image.png)

### Rules Effects

Many monster abilities can be automated by adding rules elements to the relevant ability. See the rules element page on the wiki for details on how to do this.

## Spells

### Damage
Spells which deal damage will have a button when cast that lets you roll the correct damage, and so the core damage (e.g. 6d6 fire for Fireball) doesn't need to be made into rollable text.

The exceptions are:

1) A spell that does more than one type of damage. A spell can only have one damage type in Foundry, and so any secondary types should be made into rollable buttons.

2) Spells with non-linear heightening patterns. Spells like fireball that increase in damage every level will heighten automatically. Spells like Acid Splash with more complicated patterns can't be handled by Foundry, and so these should be made into rollable buttons.

### Conditions
Spells should always have the condition linked the first time it's referenced. If there's a number associated, make sure to link it each time, like Fear:

![image](uploads/195c19a517349752b2e917770918eaac/image.png)

### Formatting
There should be a horizontal line between the main part of the spell and the heightened text.

![image](uploads/441c2a8c6be4707c5b349d8df3d18e42/image.png)

For spells with different effects on critical success through to critical failure, put each entry onto its own line - it makes it much easier to read.

You can put a horizontal line between the spell introduction and the saving throw breakdown.
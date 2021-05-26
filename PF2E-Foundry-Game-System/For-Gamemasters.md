This section will contain information for Gamemasters. Here you should find start-up guides to help you get settled in as a GM running PF2E on Foundry. We'll go through setup, world creation, what tools you have available to you as a GM, how to create a PC/NPC, and tips to help you run your games!


**Table of Contents**

[[_TOC_]]

## Getting Started



<details id="Install-World">
 <summary>How to install the PF2E Rule-set</summary>

### Installing the PF2E Game System
---
Welcome! If you're new to Foundry and you're interested in setting up a game for Pathfinder 2nd Edition (PF2E) then it can be a bit confusing at first.

This section will guide you through the steps on how to set up your world and get you acquainted with the various options that the PF2E rule-set has to offer to help you run a game.

It's fairly simple to install a rule-set for foundry from the setup screen. Just click Game Systems from the options listed at the top of the window in front of you. From here you should see an empty frame below with two buttons labeled "Install System" & "Update all". 

Click "Install system" and you'll see a new window pop-up with various rule-sets developed by the awesome community for you to add to your Foundry! In our case, we'll want to either search for it by typing Pathfinder 2e into the search bar at the top of this new window or scrolling for it alphabetically.

After you've located "Pathfinder 2e" in the list just click the button labeled "install" alongside it and you'll begin downloading the rule-set.

![image](uploads/f9185ab4879272bc343930280abf7c0a/image.png)

Please note there is currently no automatic update feature (as of Foundry 6.2) so you'll need to manually update your "Game System" every time a new update has been released. This can be done either by clicking "Check for update" or "Update all" and clicking the appropriate Update button after confirming there is a new update. 

To keep up to date with when there is a new update I would recommend that you keep an eye on the #release-annoucement channel on the [FVTT Discord server](https://discordapp.com/invite/DDBZUDf).

### Setting up a World with PF2E
---
The next step is setting up your world with the PF2E Game System! What are "worlds" you ask? "worlds" are Foundry terminology that is sort of synonymous to game tables. Each world usually represents a group, adventure, or campaign you're running. 

To start just mosy on over to the "Game Worlds" tab from your Foundry Setup screen. Again, if you've created no worlds you can expect to see a blank frame below with the only option "Create World" or "Install World". Just give this a click and a new window will pop-up with various options to customize the landing page of your New World. The most important one we'll focus on is the "Game System" option, click the box alongside it and select Pathfinder 2e from the drop-down. Give your World a title in the box above "Your World Name" and just click "Create World". Maybe something like "PF2E Foundry".


| Setting up your world | Example |
| ------ | ------ |
|  ![image](uploads/867c25e83da330e0e5adcca4e1b5b4f8/image.png) |![image](uploads/2c8480f0df53d55ae993180a4cbf1928/image.png)  |

Congratulations! You've created your first world. Now we have to launch it. You should see it listed in the Game Worlds window now, just click "Launch World" and you'll be sent to the landing page of your new world. Here you'll see any special text, effects, or markdowns you've put in the block to the right, as well as any background images you may of setup in the windows above. You'll also be able to set-up session times as well and select who to log-in as. An example of a Society Game landing page below. 

To login to your new world and start tinkering with your new world click the drop-down beside "select player" found on the top-left most window and select "Game Master." Afterward, click "Join Game Session". Behold! You have logged into your new PF2E world and can begin molding it to your nefarious designs!

![image](uploads/5d7f5ffbd385c0c7f8ea9c7e62fee91d/image.png)



</details>

## Troubleshooting and GM FAQ


<details id="Modules">
 <summary>A word of advice about modules</summary>

Foundry is developed specifically to be easy to modify, it even includes a search for modules and makes them really easy and convenient to install. But, sadly, not all modules that do interesting things are made for the pf2e system. Most of the time that is no big issue, but in rare cases modules made for another system can break your game world.

So stay safe and make sure new modules are compatible with pf2e first.

</details>

<details id="System-reinstall">
 <summary>Icons missing, compendiums empty, weird code instead of headlines</summary>

Often when an error occurs in a lot of places at once it's some issue with the installation of the PF2e system. Reinstalling the system is easy, quick, and won't break your game (but backups are always your friend - so make one of the pf2e folder).

To reinstall the system go to the setup page and uninstall Pathfinder 2e. Then go to the User Data Path found in the Configuration using a file explorer (Default: "C:\Users\<username>\AppData\Local\FoundryVTT" - replace <username> ). in the Data\systems folder in there delete the pf2e folder.

You now have a clean slate. Reinstall the Pathfinder 2e system using foundry and the problem should be resolved. 

</details>


## Community Contributed Macros

In this section, you'll find a number of community-contributed "Macros" which help speed up your games by reducing the number of steps it takes to adjust something, grant something, or adjudicate something. This can range from giving players XP, Hero points, or rolling skills from the comfort of your hot-bar! Keep in mind that these are community contributions and should not be reported as "issues" to the developers or Gitlab.

If you need help with any of these then I suggest joining us on discord and sending a message in the PF2E channel. Usually, someone there can help out.

<details id="add-hero-points">
 <summary>Add Hero Point to selected Tokens</summary>

This macro will allow you to add a Hero Point to selected Tokens.

``` js

// Add Hero Points to selected tokens, if possible. 

// by JackRandom 

 

let selectedtokens = canvas.tokens.controlled; 

if (selectedtokens.length < 1) { 

  ui.notifications.warn("You must select at least 1 token."); 

  return; 

} 

 

let Hnames = []; 

 

for (let t of selectedtokens) { 

let hprank = t.actor.data.data.attributes.heroPoints.rank; 

let hpmax = t.actor.data.data.attributes.heroPoints.max; 

if ((hprank < hpmax) && (t.actor.data.type = "character")) { 

let HeroP = hprank + 1; 

t.actor.update({'data.attributes.heroPoints.rank': HeroP}); 

Hnames.push(t.actor.data.name); 

} 

} 

 

if (Hnames.length < 1) { 

ui.notifications.warn("No selected tokens eligible to receive hero points. (Max points or not characters.)"); 

} else { 

ChatMessage.create({user: game.user._id, content : `Hero Point(s) given to ${Hnames.join(", ")}.`}, {}); 

} 
```

</details>

<details id="custom-check-macro">
 <summary>customizable Macro for generic Checks</summary>

A customizable Macro template to roll specific skills, extensible to add DCs or callback functions.

```javascript
This is all we have. slight_smile 
if (!actor) {
  ui.notifications.warn("You must have an actor selected");
} else {
  const skillName = "Medicine";
  const skillKey = "med";
  const actionSlug = "battle-medicine"
  const actionName = "Battle Medicine"

  const modifiers = []
  // list custom modifiers for a single roll here
  //const modifiers = [
  //new game.pf2e.Modifier('Expanded Healer\'s Tools', 1, 'item')
  //];

  const notes = [...token.actor.data.data.skills[skillKey].notes]; // add more notes if necessary
    // add note objects after a comma right between '.notes' and ']' Syntax for a note: {"outcome":[], "selector":"crafting", "text":'<p><a class="entity-link" draggable="true" data-entity="Item" data-id="TSxkmgfLWwNQnAnA"> Overdrive II</a><strong>Critical Success</strong></p><p><a class="entity-link" draggable="true" data-entity="Item" data-id="MDGROvBFqiOFm8Iv"> Overdrive I</a><strong>Success</strong></p>'}
  const options = token.actor.getRollOptions(['all', 'skill-check', skillName.toLowerCase()]);
  options.push(`action:${actionSlug}`); // add more traits here in new lines
  game.pf2e.Check.roll(
    new game.pf2e.CheckModifier(
      `<span class="pf2-icon">A</span> <b>${actionName}</b> - <p class="compact-text">${skillName } Skill Check</p>`,
      token.actor.data.data.skills[skillKey], modifiers ),
      { actor: token.actor, type: 'skill-check', options, notes }, // add dc: { value: 25 } in the object to roll against a dc
      event
      //for callback: ,(Roll) => {console.log(Roll);}
  );
}
```

</details>

<details id="Predicates-for-custom-macros">
 <summary>Predicates for custom macros (TBC)</summary>

```js
all

str-based
dex-based
con-based
int-based
wis-based
cha-based

attack
attack-roll
str-attack
dex-attack
con-attack
int-attack
wis-attack
cha-attack

damage

saving-throw
fortitude
reflex
will

initiative
perception
class (still subject to change)

ac

hp
hp-per-level

speed
land-speed
burrow-speed
climb-speed
fly-speed
swim-speed

skill-check
acrobatics
arcana
athletics
crafting
deception
diplomacy
intimidation
medicine
nature
occultism
performance
religion
society
stealth
survival
thievery
```
</details>

## Community Contributed Modules for Game Masters

Below you will find a number of Modules contributed by the community to help provide more resources to a Game Master running PF2E. This can include skill references, GM screens, or maps.

<details id="Skill-Screen">
  <summary>Skill References</summary>

The below module will add a journal entry to your PF2E games that detail skills and references to them.

https://raw.githubusercontent.com/llothos/PF2E-Skills-Compendium/master/module.json

![image](uploads/e569c20e49e74c9e9ec021ff8de340bd/image.png)

</details>

<details id="GM-Screen">
  <summary>GM Screen</summary>

The below module will add a journal entry to your PF2E games that are intended to be used as a GM screen.

https://gitlab.com/atakanaltiner6/pf2e-gm-screen/-/raw/master/module.json

![image](uploads/4316c8e1d4be53240b90291196b848f9/image.png)

</details>
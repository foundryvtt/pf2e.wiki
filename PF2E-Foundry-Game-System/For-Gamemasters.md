This section will contain information for Gamemasters. Here you should find start up guides to help you get settled in as a GM running PF2E on Foundry. We'll go through setup, world creation, what tools you have available to you as a GM, how to create a PC/NPC, and tips to help you run your games!


**Table of Contents**

[[_TOC_]]

## Getting Started



<details id="Install-World">
 <summary>How to install the PF2E Rule-set</summary>

### Installing the PF2E Game System
---
Welcome! If you're new to Foundry and you're interested in setting up a game for Pathfinder 2nd Edition (PF2E) than it can be a bit confusing at first.

This section will guide you through the steps on how to setup your world and get you acquainted with the various options that the PF2E rule-set has to offer to help you run a game.

Its fairly simply to install a rule-set for foundry from the setup screen. Just click Game Systems from the options listed at the top of the window in front of you. From here you should see an empty frame below with two buttons labelled "Install System" & "Update all". 

Click "Install system" and you'll see a new window pop-up with various rule-sets developed by the awesome community for you to add to your Foundry! In our case we'll want to either search for it by typing Pathfinder 2e into the search bar at the top of this new window or scrolling for it alphabetically.

After you've located "Pathfinder 2e" in the list just click the button labelled "install" alongside it and you'll begin downloading the rule-set.

![image](uploads/f9185ab4879272bc343930280abf7c0a/image.png)

Please note there is currently no automatic update feature (as of Foundry 6.2) so you'll need to manually update your "Game System" everytime a new update has been released. This can be done either by clicking "Check for update or "Update all" and clicking the appropriate Update button after confirming there is a new update. 

To keep up to date with when there is a new update I would recommend that you keep an eye on the #release-annoucement channel on the [FVTT Discord server](https://discordapp.com/invite/DDBZUDf).

### Setting up a World with PF2E
---
Next step is setting up your world with the PF2E Game System! What are "worlds" you ask? "worlds" are Foundry terminology that is sort of synomous to game tables. Each world usually represents a group, adventure or campaign you're running. 

To start just moosy on over to the "Game Worlds" tab from your Foundry Setup screen. Again, if you've created no worlds you can expect to see a blank frame below with the only option "Create World" or "Install World". Just give this a click and a new window will pop-up with various options to customise the landing page of your New World. The most important one we'll focus on is the "Game System" option, click the box alongside it and select Pathfinder 2e from the drop-down. Give your World a title in the box above "Your World Name" and just click "Create World". Maybe something like "PF2E Foundry".


| Setting up your world | Example |
| ------ | ------ |
|  ![image](uploads/867c25e83da330e0e5adcca4e1b5b4f8/image.png) |![image](uploads/2c8480f0df53d55ae993180a4cbf1928/image.png)  |

Congratulations! You've created your first world. Now we have to launch it. You should see it listed in the Game Worlds window now, just click "Launch World" and you'll be sent to the landing page of your new world. Here you'll see any special text, effects or markdowns you've put in the block to the right, as well as any background images you may of setup in the windows above. You'll also be able to set-up session times as well and select who to log-in as. An example of a Society Game landing page below. 

To login to your new world and start tinkering with your new world click the drop-down besides "select player" found on the top-left most window and select "Game Master." Afterwards click "Join Game Session". Behold! You have logged into your new PF2E world and can begin molding it to your nefarious designs!

![image](uploads/5d7f5ffbd385c0c7f8ea9c7e62fee91d/image.png)



</details>


## Community Contributed Macros

In this section you'll find a number of community contributed "Macros" which help speed up your games by reducing the amount of steps it takes to adjust something, grant something or adjudicate something. This can range from giving players XP, Hero points or rolling skills from the comfort of your hot-bar! Keep in mind that these are community contributed and should not be reported as "issues" to the developers or Gitlab.

If you need help with any of these than I suggest joining us on discord and sending a message in the PF2E channel. Usually someone there can help out.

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

ui.notifications.warn("No slected tokens eligible to receive hero points. (Max points or not characters.)"); 

} else { 

ChatMessage.create({user: game.user._id, content : `Hero Point(s) given to ${Hnames.join(", ")}.`}, {}); 

} 
```

</details>

<details id="Skill-Rolls-GM">
 <summary>Roll Perception Secretly for Targets</summary>

This Macro allows the GM to roll a selected skill from the selected token (NPC/PC)

```javascript
for (let token of canvas.tokens.controlled) {
  const actor = token.actor;
  const roll = new Roll("1d20 + @attributes.perception.value", actor.getRollData()).roll();
  roll.toMessage({flavor: `Privately rolled ${actor.name} Perception:`}, {rollMode: 'gmroll'});
}
```

</details>

<details id="Rest-Macro">
 <summary>Rest Macro (Restores spell slots, resolve bonuses and updates Doom Status)  </summary>

Simple macro that restores HP based on level, recoevrs spell slots, Resolve bonus and updates Doom Status.

let toChat = (content) => {
    let chatData = {
        user: game.user.id,
        content,
        speaker: ChatMessage.getSpeaker(),
    };
    ChatMessage.create(chatData, {});
};

//this function feels like it shouldn't be necessary, but I don't see a cleaner way to do it.
let getSlotLevel = (spellcastingEntry,level) => {
     switch (level) {
        case 1:
            return spellcastingEntry.data.slots.slot1;
        case 2:
            return spellcastingEntry.data.slots.slot2;
        case 3:
            return spellcastingEntry.data.slots.slot3;
        case 4:
            return spellcastingEntry.data.slots.slot4;
        case 5:
            return spellcastingEntry.data.slots.slot5;
        case 6:
            return spellcastingEntry.data.slots.slot6;
        case 7:
            return spellcastingEntry.data.slots.slot7;
        case 8:
            return spellcastingEntry.data.slots.slot8;
        case 9:
            return spellcastingEntry.data.slots.slot9;
        case 10:
            return spellcastingEntry.data.slots.slot10;
        default:
            return undefined;
    } 
};

let applyChanges = false;
new Dialog({
  title: `Rest`,
  content: `
    <div>Rest for the night?</div>
    `,
  buttons: {
    yes: {
      icon: "<i class='fas fa-check'></i>",
      label: `Rest`,
      callback: () => applyChanges = true
    },
    no: {
      icon: "<i class='fas fa-times'></i>",
      label: `Cancel`
    },
  },
  default: "yes",
  close: html => {
    if (applyChanges) {
        for ( let token of canvas.tokens.controlled ) {
            console.log(token);
            const {name} = token;
            var currentSlot=0;
            var stop = false;
            const {sp, hp} = token.actor.data.data.attributes;
            const {abilities} = token.actor.data.data;
            const {level, keyability} = token.actor.data.data.details;
            var frBonus = 1;
            const FastRecovery = token.actor.data.items.find(({name}) => name === "Fast Recovery");
            if (FastRecovery) { frBonus = 2 }
            var dmBonus = level.value;
            var dmDoom = 1;
            const hpRestored = (Math.max(abilities.con.mod,1)*dmBonus)*frBonus;
            const spellcastingEntries = token.actor.data.items.filter(i => i.type === "spellcastingEntry" && i.name !== "Scrolls");
            
            
            for(const entry of spellcastingEntries)
            {
                console.log(entry);
                switch (entry.data.prepared.value) {
                    case 'prepared':
                        for(let slotLevel = 1; slotLevel <= 10;slotLevel++)
                            {
                                currentSlot = 0;
                                stop = false;
                                while (stop == false)
                                {
                                    if (typeof getSlotLevel(entry,slotLevel).prepared[currentSlot] === 'undefined' )
                                    {
                                       stop = true;
                                    }
                                    else
                                    {
                                        getSlotLevel(entry,slotLevel).prepared[currentSlot].expended = false;
                                        currentSlot++;
                                    }
                                }
                            }
                        break;
                    case 'spontaneous':
                        for(let slotLevel = 1; slotLevel <= 10;slotLevel++)
                        {
                            getSlotLevel(entry,slotLevel).value = getSlotLevel(entry,slotLevel).max;
                        }
                        break;
                    case '': //focus spells
                        entry.data.focus.points = entry.data.focus.pool;
                        break;
                }
            }
            //token.actor.update({'':0});
            toChat(`${name} goes to bed. ${hpRestored} HP restored. All spell slots recovered. Resolve points refreshed. Doomed Status updated.`);
            token.actor.update({
                'data.attributes.hp.value': Math.clamped(0, hp.value+hpRestored, hp.max),
                'data.attributes.sp.value': sp.max,
                'data.attributes.resolve.value': abilities[keyability.value].mod,
                'data.attributes.doomed.value': Math.max(token.actor.data.data.attributes.doomed.value - dmDoom, 0)
            });
        }
      }
    }
}).render(true);
```

</details>

<details id="Inspire-Courage-group-GM">
 <summary>Inspire courage group toggling for the GM</summary>

The macro below will allow the GM to toggle the Inspire Courage ability on selected tokens as a group.



```js
game.user.targets.forEach(t => {
  (async () => {
    if (t.actor) {
      if (t.actor.data.type === 'character') {
        if ((t.actor.data.data.customModifiers['attack'] || []).some(modifier => modifier.name === 'Inspire Courage')) {

          await t.actor.removeCustomModifier('attack', 'Inspire Courage');
          await t.actor.removeCustomModifier('damage', 'Inspire Courage');
          await t.actor.removeCustomModifier('will', 'Inspire Courage');

          if (t.data.effects.includes("systems/pf2e/icons/spells/travelers-transit.jpg")) {
            await t.toggleEffect("systems/pf2e/icons/spells/travelers-transit.jpg");
          }

          ui.notifications.warn(`${t.actor.data.name} stops being inspired (Courage).`);

        } else {
          await t.actor.addCustomModifier('attack', 'Inspire Courage', 1, 'status');
          await t.actor.addCustomModifier('damage', 'Inspire Courage', 1, 'status');
          await t.actor.addCustomModifier('will', 'Inspire Courage', 1, 'status', { all: ['fear'] });

          if (!t.data.effects.includes("systems/pf2e/icons/spells/travelers-transit.jpg")) {
            await t.toggleEffect("systems/pf2e/icons/spells/travelers-transit.jpg");
          }

          ui.notifications.warn(`${t.actor.data.name} is now inspired (Courage).`);

        }
      } else ui.notifications.warn(`No PC selected !`);
    } else ;
  })();
});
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

Below you will find a number of Modules contributed by the community to help provide more resources to a Game Master running PF2E. This can include skill references, GM screens or maps.

<details id="Skill-Screen">
  <summary>Skill References</summary>

The below module will add a journal entry to your PF2E games that detail skills and references to them.

https://raw.githubusercontent.com/llothos/PF2E-Skills-Compendium/master/module.json

![image](uploads/e569c20e49e74c9e9ec021ff8de340bd/image.png)

</details>

<details id="GM-Screen">
  <summary>GM Screen</summary>

The below module will add a journal entry to your PF2E games that is intended to be used as a GM screen.

https://gitlab.com/atakanaltiner6/pf2e-gm-screen/-/raw/master/module.json

![image](uploads/4316c8e1d4be53240b90291196b848f9/image.png)

</details>

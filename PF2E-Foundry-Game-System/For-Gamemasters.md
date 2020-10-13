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

<details id="Skill-Rolls-GM">
 <summary>Roll Skills/saves for selected targets</summary>

This macro will allow you to roll skill rolls for the selected target from your hotbar. Whether they are a PC or NPC.

```
let mustRoll;

const options = [
  {group: "Perception"},
  {name: "Perception", rollType: "attributes", item: "perception"},
  {group: "Saves"},
  {name: "Fortitude", rollType: "saves", item: "fortitude"},
  {name: "Reflex", rollType: "saves", item: "reflex"},
  {name: "Will", rollType: "saves", item: "will"},
  {group: "Skills"},
  {name: "Acrobatics", rollType: "skills", item: "Acrobatics", ability: "dex"},
  {name: "Arcana", rollType: "skills", item: "Arcana", ability: "int"},
  {name: "Athletics", rollType: "skills", item: "Athletics", ability: "str"},
  {name: "Crafting", rollType: "skills", item: "Crafting", ability: "int"},
  {name: "Deception", rollType: "skills", item: "Deception", ability: "cha"},
  {name: "Diplomacy", rollType: "skills", item: "Diplomacy", ability: "cha"},
  {name: "Intimidation", rollType: "skills", item: "Intimidation", abr: "itm", ability: "cha"},
  {name: "Medicine", rollType: "skills", item: "Medecine", ability: "wis"},
  {name: "Nature", rollType: "skills", item: "Nature", ability: "wis"},
  {name: "Occultism", rollType: "skills", item: "Occultism", ability: "int"},
  {name: "Performance", rollType: "skills", item: "Performance", abr: "prf", ability: "cha"},
  {name: "Religion", rollType: "skills", item: "Religion", ability: "wis"},
  {name: "Society", rollType: "skills", item: "Society", ability: "int"},
  {name: "Stealth", rollType: "skills", item: "Stealth", ability: "dex"},
  {name: "Survival", rollType: "skills", item: "Survival", ability: "wis"},
  {name: "Thievery", rollType: "skills", item: "Thievery", ability: "dex"},
];

let content = `<div class="form-group"><p><label>What to roll : </label><select id="selectTest">`;
for (let i = 0 ; i < options.length ; i++) {
  if (options[i].group !== undefined)
    content += `<optgroup label='${options[i].group}'/>`;
  else
    content += `<option value='${i}'>${options[i].name}</option>`;
}
content += `</select></p>`;
content += `<p><label>DC (optional) : </label><input id="dcTest" type="number" style="width: 80px" /></p>`
content += `</div>`;

let dialog = new Dialog({
  title: "Multi-token check",
  content: content,
  buttons: {
    roll: {
      icon: "<i class='fas fa-check'></i>",
      label: "Roll the die!",
      callback: () => mustRoll = true,
    },
    cancel: {
      icon: "<i class='fas fa-times'></i>",
      label: "Cancel",
      callback: () => mustRoll = false,
    },
  },
  default: "roll",
  close: html => {
    if (mustRoll) {
      let choice = options[html.find('#selectTest')[0].value];
      let dc = Number(html.find('#dcTest')[0].value);
      if (isNaN(dc) || dc == 0) dc = undefined;
      globalRoll(choice, dc);
    }
  }
});

dialog.render(true);

function globalRoll(option, dc) {
  let targets = canvas.tokens.controlled;
  let output = `<h2>${option.name}${dc !== undefined ? " (DD " + dc + ")" : ""}</h2>`;

  for (let target of targets) {
    let isPC = target.actor.data.type === "character";
    let {mod, rank} = getModAndRank(target, isPC, option);
    output += testOutput (target.name, isPC, rank, mod, dc);
  }

  let chatData = {
    user: game.user._id,
    content: output,
    whisper: [game.user._id],
  };
  ChatMessage.create(chatData, {});
}

function getModAndRank (target, isPC, option) {
  let mod;
  let rank;
  if (option.rollType === "skills") {
    // SPECIAL CASE : SKILLS ARE DIFFERENT FOR PCs and NPCs
    if (isPC) {
      // SKILL FOR PC
      let abrev = (option.abr === undefined) ? option.item.substring(0,3).toLowerCase() : option.abr;
      mod = target.actor.data.data[option.rollType][abrev].value;
      rank = target.actor.data.data[option.rollType][abrev].rank;
    } else {
      // SKILL FOR NPC
      let level = target.actor.data.data.details.level.value;
      let itemSkill = target.actor.data.items.find(item => item.name === option.item);
      if (itemSkill !== undefined) {
        mod = itemSkill.data.mod.value;
        if (level >= 17)
          rank = 4;
        else if (level >= 9)
          rank = 3;
        else if (level >= 5)
          rank = 2;
        else
          rank = 1;
      } else {
        mod = target.actor.data.data.abilities[option.ability].mod;
        rank = 0;
      }
    }
  } else {
    // PERCEPTION / SAVES FOR PCs and NPCs
    mod = target.actor.data.data[option.rollType][option.item].value;
    if (isPC) {
      rank = target.actor.data.data[option.rollType][option.item].rank;
    } else if (option.item === "perception") {
      let level = target.actor.data.data.details.level.value;
      if (level >= 13)
        rank = 4;
      else if (level >= 7)
        rank = 3;
      else
        rank = 2;
    }
  }
  return {mod, rank};
}

function rankToText (rank) {
  switch (rank) {
    case 4: return "Legendary";
    case 3: return "Master";
    case 2: return "Expert";
    case 1: return "Trained";
    case 0: return "Untrained";
  }
}

function rollResult (resRoll, dc, resd20) {
  let res;
  if (resRoll >= dc + 10)
    res = 3;
  else if (resRoll >= dc)
    res = 2;
  else if (resRoll > dc - 10)
    res = 1;
  else
    res = 0;
  if (resd20 == 20) {
    res++;
    if (res > 3) res = 3;
  } else if (resd20 == 1) {
    res--;
    if (res < 0) res = 0;
  }
  switch (res) {
    case 3: return {res: "Critical success", color: "lime"};
    case 2: return {res: "Success", color: "palegreen"};
    case 1: return {res: "Failure", color: "khaki"};
    case 0: return {res: "Critical failure", color: "darkkhaki"};
  }
}


function testOutput (name, isPC, rank, mod, dc) {
  let rankDescription = "";
  if (rank !== undefined) {
    rankDescription = " (" + rankToText(rank);
    if (!isPC) rankDescription += "?";
    rankDescription += ")";
  }

  let roll = new Roll('1d20').roll();
  let resd20 = roll._result;
  let resRoll = Number(resd20) + mod;

  let style=`border: 1px solid darkgrey;
             padding: 2px;
             margin: 0 0 4px 0;
             display: flex;
             justify-content: space-between;`;
  let resDescription = "";
  if (dc !== undefined) {
    let res = rollResult(resRoll, dc, resd20);
    resDescription = res.res;
    style += `background-color: ${res.color};`;
  }

  let output = `<h4 style="margin-bottom: 2px">${name}${rankDescription}</h4>`;
  output += `<div style="${style}">
      <span>1d20 + ${mod} = <strong>${resRoll}</strong></span>
      <span>${resDescription}</span>
    </div>`
  return output;
}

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

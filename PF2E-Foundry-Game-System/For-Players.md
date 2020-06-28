This section will contain information for Players

PF2E is a complex beast with a plethora of abilities, feats, and special powers which all have varying effects on the world. Thanks to the amazing efforts of the Pathfinder 2e dev community many of these have been automated and The Character Sheet does most of the heavy lifting for you.

Below you'll find a detailed guide on the character sheet, how to create a character, create custom content and a section dedicated to community created macros that help bring additional functionality to your games. 

[[_TOC_]]

## The Character Sheet

To be completed soon! WIP!

## Community Macros

Below you'll find Macros built by the community to automate, improve, or support many of the mechanics found in the PF2E Game System.

Please keep in mind that these are community made and any issues with them should not be reported to the PF2E Developers. 

If you are new to macros/scripts and don't know how to add them, no worries! Its really easy. 

To begin using any of the macros below just click on a blank space on your hotbar and you'll see a pop-up appear with your new blank macro! Just simply change the "type" to "Script" from the dropdown menu alongside it and paste the code blocks listed below on this page for the macro you wish to add. Click "save macro" and you're done!

Creating a New Macro             |  Pasting in the code block
:-------------------------:|:-------------------------:
![image](uploads/a8e44c7f361852e1bcc038cbfbbd9784/image.png) | ![image](uploads/7412b716b642a03c580eeea59e6ecb0a/image.png)

---

### Actions/Abilities (Such as Rage, Raise Shield etc)

<details id="roll-attack">
  <summary>Roll Weapon Attack</summary>

Strike with Weapon (Attack)

The Macro below will allow you to roll the attack of the "fist" strike listed on The Character Sheet.

**Note** To edit this to work with other weapons on your sheet, you simply need to change the name 'Fist' to the exact name of the weapon you wish to roll attack for.

``` js
let weapon = 'Fist';

(actor.data.data.actions ?? []).filter(action => action.type === 'strike').find(strike => strike.name === weapon)?.attack(event); 
```

The Macro below will allow you to roll the **2nd MAP** attack of the "fist" strike listed on The Character Sheet.

**Note** To edit this to work with other weapons on your sheet, you simply need to change the name 'Fist' to the exact name of the weapon you wish to roll attack for.

 ```  js
let weapon = 'Fist';

(actor.data.data.actions ?? []).filter(action => action.type === 'strike').find(strike => strike.name === weapon)?.variants[1]?.roll(event);
```

The Macro below will allow you to roll the **3rd MAP** attack of the "fist" strike listed on The Character Sheet.

**Note** To edit this to work with other weapons on your sheet, you simply need to change the name 'Fist' to the exact name of the weapon you wish to roll attack for.

 ```  js
let weapon = 'Fist';

(actor.data.data.actions ?? []).filter(action => action.type === 'strike').find(strike => strike.name === weapon)?.variants[2]?.roll(event);
```
</details>

<details id="roll-damage">
  <summary>Roll Weapon Damage </summary>

---
**Strike with Weapon (Damage)**

The Macro below will allow you to roll the damage of the "fist" strike listed on The Character Sheet.

**Note** To edit this to work with other weapons on your sheet, you simply need to change the name 'Fist' to the exact name of the weapon you wish to roll damage for.

``` js
let weapon = 'Fist';
let bonusdice = '';
(actor.data.data.actions ?? []).filter(action => action.type === 'strike').find(strike => strike.name === weapon)?.damage(event, [bonusdice]);
```
---
**Strike with Weapon (Critical)**

The Macro below will allow you to roll the damage of the "fist" strike listed on The Character Sheet.

**Note** To edit this to work with other weapons on your sheet, you simply need to change the name 'Fist' to the exact name of the weapon you wish to roll critical for.
``` js
let weapon = 'Fist';
let bonusdice = '';
(actor.data.data.actions ?? []).filter(action => action.type === 'strike').find(strike => strike.name === weapon)?.critical(event, [bonusdice]);
```
</details>

<details id="toggle-raise-shield">
  <summary>Toggle Raise Shield</summary>

This Macro will allow you to emulate the "Raise Shield" action on your selected character, adding the AC of your shield to your characters current AC. This macro will do three things.

1. Look for an item type of 'shield' and find its shield ac value.
2. Add shield icon to selected characters token.

**note**

You must have a shield type item equipped or this Macro will not function as intended.

When pressed again while selected character has "raise shield" will remove the icon and ac bonus from the character sheet.

```js
// 'Raise Shield' macro that will raised a shield the character has equipped
let messageContent = ''
if (!actor) {
  ui.notifications.warn("You must have an actor selected.");
  return
}

(async () => {
    const shield = actor.data.items.filter(item => item.type === 'armor')
        .filter(armor => armor.data.armorType.value === 'shield')
        .find( shield => shield.data.equipped.value);
    if (shield) {
        if (token.data.effects.includes("systems/pf2e/icons/conditions-2/status_acup.png"))
{
        actor.removeCustomModifier('ac', 'Raised Shield')
        token.toggleEffect("systems/pf2e/icons/conditions-2/status_acup.png")
                messageContent = 'Lowers their shield'
        }else
        {
        actor.addCustomModifier('ac', 'Raised Shield', Number(shield.data.armor.value), 'circumstance');
        token.toggleEffect("systems/pf2e/icons/conditions-2/status_acup.png")
                messageContent = 'Raises their shield'
        };  
     

 } else ui.notifications.warn("You must have a shield equipped.");

})();
// create the message
if (messageContent !== '') {
  let chatData = {
    user: game.user._id,
    speaker: ChatMessage.getSpeaker(),
    content: messageContent,
  };
  ChatMessage.create(chatData, {});
}
```
</details>

<details id="toggle-inspire-courage">
  <summary>Toggle Inspire Courage</summary>

This Macro will allow you to Toggle "Inspire Courage" on your selected character. This macro will do three things.

1. Add a attack bonus of 1 to to weapon attacks rolls made from the Experimental strike section.
2. Add a damage bonus of 1 to to weapon damage rolls made from the Experimental strike section.
3. Add an icon to indicate that the selected token has the effects of Inspire Courage.


Finally, when pressed again while under the effects of "Inspire Courage" will remove the attack and damage bonus.

``` js
(async () => {
  let messageContent = '';
  if (actor) {
    if ((actor.data.data.customModifiers['attack'] || []).some(modifier => modifier.name === 'Inspire Courage')) {

      await actor.removeCustomModifier('attack', 'Inspire Courage');
      await actor.removeCustomModifier('damage', 'Inspire Courage');

      if (token.data.effects.includes("systems/pf2e/icons/conditions-2/status_hero.png")) {

        await token.toggleEffect("systems/pf2e/icons/conditions-2/status_hero.png")

      }

      messageContent = 'Is no longer Inspired.'

    } else

    {
      await actor.addCustomModifier('attack', 'Inspire Courage', 1, 'status');
      await actor.addCustomModifier('damage', 'Inspire Courage', 1, 'status');

      if (!token.data.effects.includes("systems/pf2e/icons/conditions-2/status_hero.png")) {

        await token.toggleEffect("systems/pf2e/icons/conditions-2/status_hero.png")

      }

      messageContent = 'Is Inspired!'

    };
    // create the message 

    if (messageContent !== '') {

      let chatData = {

        user: game.user._id,

        speaker: ChatMessage.getSpeaker(),

        content: messageContent,

      };

      await ChatMessage.create(chatData, {});

    }
  } else {
    ui.notifications.warn("You must have an actor selected.");
  }
})();
```
</details>

<details id="toggle-rage">
  <summary>Toggle Rage</summary>

This Macro will allow you to Toggle "Rage" on your selected character. This macro will do four things.

1. Add Temp HP to your character based on your level and con mod as per the rage action.
2. reduce the the characters armor class by 1.
3. Adds 2 damage to weapon attacks made from the experimental strike section.
4. Add an icon to the token to indicate that it is raging.

Finally, when pressed again while Raging it will remove the armor class reduction, damage and temp hp. 

**Note** This will remove all temp hp from the selected character, regardless of source. IE if you have temp hp from rage and from another spell toggling Rage "off" will remove ALL temp hp. To remove this functionality just delete the line between the comments in the script below.


``` js
(async () => {
if (actor) {
  if ((actor.data.data.customModifiers['ac'] || []).some(modifier => modifier.name === 'Rage')) {
    await actor.removeCustomModifier('ac', 'Rage')
    await actor.removeCustomModifier('damage', 'Rage')
/// Remove the line below if you do not wish for your character to lose all temp hp when toggled "off".
    await actor.update({'data.attributes.hp.temp': 0});
/// Remove the line above if you do not wish for your character to lose all temp hp when toggled "off".
    if (token.data.effects.includes("systems/pf2e/icons/features/classes/rage.jpg")) {
      token.toggleEffect("systems/pf2e/icons/features/classes/rage.jpg")
    }
  } else {
    const tmpHP = (actor.data.data.details.level.value + actor.data.data.abilities.con.mod);
    if (actor.data.data.attributes.hp.temp < tmpHP) {
      await actor.update({'data.attributes.hp.temp': tmpHP});
    }
    await actor.addCustomModifier('ac', 'Rage', -1, 'untyped');
    await actor.addCustomModifier('damage', 'Rage', 2, 'status');
    if (!token.data.effects.includes("systems/pf2e/icons/features/classes/rage.jpg")) {
      token.toggleEffect("systems/pf2e/icons/features/classes/rage.jpg")
    }
  }
} else {
  ui.notifications.warn("You must have an actor selected.");
}
})(); 
```
</details>

<details id="Recall-knowledge">
  <summary>Recall-knowledge Check</summary>

```javascript
let optsTraits = [
  {name: "Aberration (Occultism)", skills: ["Occultism"]},
  {name: "Animal (Nature)", skills: ["Nature"]},
  {name: "Astral (Occultism)", skills: ["Occultism"]},
  {name: "Beast (Arcana, Nature)", skills: ["Arcana", "Nature"]},
  {name: "Celestial (Religion)", skills: ["Religion"]},
  {name: "Construct (Arcana, Crafting)", skills: ["Arcana", "Crafting"]},
  {name: "Dragon (Arcana)", skills: ["Arcana"]},
  {name: "Elemental (Arcana, Nature)", skills: ["Arcana", "Nature"]},
  {name: "Ethereal (Occultism)", skills: ["Occultism"]},
  {name: "Fey (Nature)", skills: ["Nature"]},
  {name: "Fiend (Religion)", skills: ["Religion"]},
  {name: "Fungus (Nature)", skills: ["Nature"]},
  {name: "Humanoid (Society)", skills: ["Society"]},
  {name: "Monitor (Religion)", skills: ["Religion"]},
  {name: "Ooze (Occultism)", skills: ["Occultism"]},
  {name: "Plant (Nature)", skills: ["Nature"]},
  {name: "Spirit (Occultism)", skills: ["Occultism"]},
  {name: "Undead (Religion)", skills: ["Religion"]},
];

let optsLevels = [
  // Set DC based on creature level. Had to guess -1 and -2 as these are not in book. 
	{level: "-2", dc: "11"},
	{level: "-1", dc: "13"},
	{level: "0", dc: "14"},
	{level: "1", dc: "15"},
	{level: "2", dc: "16"},
	{level: "3", dc: "18"},
	{level: "4", dc: "19"},
	{level: "5", dc: "20"},
	{level: "6", dc: "22"},
	{level: "7", dc: "23"},
	{level: "8", dc: "24"},
	{level: "9", dc: "26"},
	{level: "10", dc: "27"},
	{level: "11", dc: "28"},
	{level: "12", dc: "30"},
	{level: "13", dc: "31"},
	{level: "14", dc: "32"},
	{level: "15", dc: "34"},
	{level: "16", dc: "35"},
	{level: "17", dc: "36"},
	{level: "18", dc: "38"},
	{level: "19", dc: "39"},
	{level: "20", dc: "40"},
	{level: "21", dc: "42"},
	{level: "22", dc: "44"},
	{level: "23", dc: "46"},
	{level: "24", dc: "48"},
	{level: "25", dc: "50"},
];

let optsRarities = [
  // creature rarity
  {rarity: "Common", dc: "0"},
  {rarity: "Uncommon", dc: "2"},
  {rarity: "Rare", dc: "5"},
  {rarity: "Unique", dc: "10"}
];

let optsQuestions = [
  // Type of question. 
	{question: "Yes or No (Is it immune to fire?)", dc: "0"},
	{question: "Specific (What are its resistances?)", dc: "2"},
	{question: "Generic (Tell me anything I can remember)", dc: "-2"},
];

// Main code

let targets = canvas.tokens.controlled;

let pc;
let creature;
for (let target of targets) {
  if (target.actor.data.type === "character" && pc === undefined) {
    pc = target.actor;
  } else if (target.actor.data.type === "npc" && creature === undefined) {
    creature = target.actor;
  }
}
if (pc === undefined) {
  ui.notifications.warn("You must target a player token.");
  return;
}

let mustRoll;
recallKnowledgeDialog(pc, creature).render(true);

// Dialog for Recall Knowledge

function recallKnowledgeDialog(pc, creature) {
  let content = `<p><strong>Character:</strong> ${pc.name}<br/>`;
  content += '<strong>Creature:</strong> ';
  content += creature === undefined ? 'unknown' : creature.name;
  content += '</p>';
  content += '<hr/>';

  content += '<div class="form-group">';
  content += '<p><label>Creature Trait : </label><select id="creatureskill">';
  for (let i = 0 ; i < optsTraits.length ; i++) {
    content += `<option value='${i}'`;
    if (creature != undefined &&
      creature.data.data.traits.traits.value.includes(
        firstWord(optsTraits[i].name).toLowerCase()
        )) {
      content += 'selected';
    }
    content += `>${optsTraits[i].name}</option>`;
  }
  content += '</select></p>';
  content += '<p><label>Creature Level : </label><select id="dclevel">';
  for (let i = 0 ; i < optsLevels.length ; i++) {
    content += `<option value='${i}'`;
    if (creature !== undefined &&
      creature.data.data.details.level.value == optsLevels[i].level) {
      content += ' selected';
    }
    content += `>${optsLevels[i].level}</option>`;
  }
  content += '</select></p>';
  content += '<p><label>Creature Rarity : </label><select id="creaturerarity">';
  for (let i = 0 ; i < optsRarities.length ; i++) {
    content += `<option value='${i}'`;
    if (creature !== undefined &&
      creature.data.data.traits.rarity.value == optsRarities[i].rarity.toLowerCase()) {
      content += ' selected';
    }
    content += `>${optsRarities[i].rarity}</option>`;
  }
  content += '</select></p>';
  content += '<p><label>Question Type : </label><select id="questiontype">';
  for (let i = 0 ; i < optsQuestions.length ; i++) {
    content += `<option value='${i}'>${optsQuestions[i].question}</option>`;
  }
  content += '</select></p>';
  content += '</div>';

  return new Dialog({
    title: "RECALL KNOWLEDGE",
    content: content,
    buttons: {
      roll: {
        icon: "<i class='fas fa-check'></i>",
        label: "Roll!",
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
        let chosenTrait = optsTraits[html.find('#creatureskill')[0].value];
        let chosenLevel = optsLevels[html.find('#dclevel')[0].value];
        let chosenQuestion = optsQuestions[html.find('#questiontype')[0].value];
        let chosenRarity = optsRarities[html.find('#creaturerarity')[0].value];
        recallRoll(chosenTrait, chosenLevel, chosenQuestion, chosenRarity);
      }
    }
  });
}

// Roll Recall Knowledge

function recallRoll(chosenTrait, chosenLevel, chosenQuestion, chosenRarity) {
  let mod = -100;
  let rank;
  let skill;
  for (let sk of chosenTrait.skills) {
    let {mod:modSkill, rank:rankSkill} = getModRank(pc, sk);
    if (modSkill > mod) {
      mod = modSkill;
      rank = rankSkill;
      skill = sk;
    }
  }
  let totaldc = Number(chosenLevel.dc) + Number(chosenQuestion.dc) + Number(chosenRarity.dc);

  let output = '<h2>Recall knowledge</h2>';
  let description = `<strong>Character:</strong> ${pc.name}<br/>`;
  description += '<strong>Target:</strong> ';
  if (creature !== undefined) {
    description += creature.name + ', ';
  }
  description += `${firstWord(chosenTrait.name)} ${chosenLevel.level} `;
  description += `(${chosenRarity.rarity})<br/>`;
  description += `<strong>Skill:</strong> ${skill} (`;
  if (mod >= 0) {
    description += '+';
  }
  description += `${mod}, ${rankToText(rank)}) vs DC ${totaldc}`;

  output += testOutput (description, mod, totaldc);

  let chatData = {
    user: game.user._id,
    content: output,
    whisper: [game.user._id],
  };
  ChatMessage.create(chatData, {});
}

// Check output

function testOutput (description, mod, dc) {
  let roll = new Roll('1d20').roll();
  let resd20 = roll._result;
  let resRoll = Number(resd20) + mod;

  let style=`border: 1px solid darkgrey;
             padding: 2px;
             margin: 0 0 4px 0;
             display: flex;
             justify-content: space-between;`;
  let resDescription = "";
  
	let res = rollResult(resRoll, dc, resd20);
	resDescription = res.res;
	style += `background-color: ${res.color};`;
  

  let output = `<p style="margin-bottom: 2px">${description}</p>`;
  output += `<div style="${style}">
      <span>1d20 + ${mod} = <strong>${resRoll}</strong></span>
      <span>${resDescription}</span>
    </div>`
  return output;
}

// Misc functions

function firstWord (str) {
  return str.substr(0, str.indexOf(" "));
}

function getModRank (target, skill) {
  let abrev = skill.substring(0,3).toLowerCase();
  let mod = target.data.data.skills[abrev].value;
  let rank = target.data.data.skills[abrev].rank;
  return {mod,rank};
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

function rankToText (rank) {
  switch (rank) {
    case 4: return "Legendary";
    case 3: return "Master";
    case 2: return "Expert";
    case 1: return "Trained";
    case 0: return "Untrained";
  }
}
```
</details>

### Passive/Situational Bonuses (Such as Sneak attack)

<details id="bonus-dice">
  <summary>Set up bonus dice such as Sneak Attack </summary>

**WARNING**

This is not a standalone macro and requires that you update "bonusdice" shown in the previous damage macros in this wiki  OR with experience simply change the parameter within the events call to the name set by the macro below.

The plan is to have this incorperated within Character sheets later on so it is more user friendly but I will leave the basic template here so others may benefit from it. It should be self-explantory enough to be able to modify for any other needs.

**Sneak Attack**

To add 2d6 worth of Sneak Attack damage to your dice rolls you have to first run the macro below. 

``` js
actor.addDamageDice({
    selector: 'damage',
    name: 'Sneak Attack',
    diceNumber: 2,
    dieSize: 'd6',
    category: 'precision',
    options: {
      any: ['agile', 'finesse', 'ranged'],
      all: ['sneak-attack']
    }
});
```

To then invoke sneak attack in addition to your normal weapon damage rolls you must now include the name given to it in your damage macro. An example is shown below.

``` js
let weapon = 'Fist';
let bonusdice = 'sneak-attack';
(actor.data.data.actions ?? []).filter(action => action.type === 'strike').find(strike => strike.name === weapon)?.critical(event, [bonusdice]);
```

Finally, if you need to remove the sneak-attack damage dice from the character sheet you just need to run the macro below

```js
actor.removeDamageDice('damage', 'sneak-attack');
```

</details>

<details id="weapon-specialization">
  <summary>Set up Weapon Specialization</summary>

**Weapon Specialization**

This will add Weapon Specialization damage bonuses to your selected character based on whether they are an expert, master or legendary in the weapon proficiency

```javascript
(async () => {
  await actor.addCustomModifier('expert-damage', 'Weapon Specialization', 2, 'untyped');
  await actor.addCustomModifier('master-damage', 'Weapon Specialization', 3, 'untyped');
  await actor.addCustomModifier('legendary-damage', 'Weapon Specialization', 4, 'untyped');
})();
```
---

**Greater Weapon Specialization**

This will update weapon specialization to the next level of greater weapon specialization. 

Damage bonus values on your selected character will be updated to the Greater Weapon Specialization damage bonus values.

```javascript
(async () => {
  await actor.removeCustomModifier('expert-damage', 'Weapon Specialization');
  await actor.removeCustomModifier('master-damage', 'Weapon Specialization');
  await actor.removeCustomModifier('legendary-damage', 'Weapon Specialization');
  await actor.addCustomModifier('expert-damage', 'Greater Weapon Specialization', 4, 'untyped');
  await actor.addCustomModifier('master-damage', 'Greater Weapon Specialization', 6, 'untyped');
  await actor.addCustomModifier('legendary-damage', 'Greater Weapon Specialization', 8, 'untyped');
})();
```
</details>

### Skills

<details>
  <summary>Rolling Skills from hotbar</summary>

These will allow you to roll a skill of the selected character from your hotbar.

Perception

```actor.data.data.attributes.perception.roll(event);```


Acrobatics

```actor.data.data.skills.acr.roll(event);```

Arcana

```actor.data.data.skills.arc.roll(event);```

Craft

```actor.data.data.skills.cra.roll(event);```

Deception

```actor.data.data.skills.dec.roll(event);```

Diplomacy

```actor.data.data.skills.dip.roll(event);```

Intimidate

```actor.data.data.skills.int.roll(event);```

Medicine

```actor.data.data.skills.med.roll(event);```

Nature

```actor.data.data.skills.nat.roll(event);```

Occultism

```actor.data.data.skills.occ.roll(event);```

Performance

```actor.data.data.skills.per.roll(event);```

Religion

```actor.data.data.skills.rel.roll(event);```

Society

```actor.data.data.skills.soc.roll(event);```

Stealth

```actor.data.data.skills.ste.roll(event);```

Survival

```actor.data.data.skills.sur.roll(event);```

Thievery

```actor.data.data.skills.thi.roll(event);```


</details>

<details id="Pathfinder-Agent-Dedication">
  <summary>Pathfinder Agent Dedication</summary>

This macro will add the Pathfinder Agent Dedication skill to your character sheet. 

``` js
const level = actor.data.data.details.level.value; 
const skills = Object.values(actor.data.data.skills); 
(async () => { 
  for (const skill of skills) { 
    await actor.removeCustomModifier(skill.name, 'Pathfinder Agent Dedication');
    if (skill.rank === 0) {
      await actor.addCustomModifier(skill.name, 'Pathfinder Agent Dedication', level, 'proficiency'); 
    }
  } 
})();
```

</details>


### Other automations


<details>
  <summary> Consumable Tracking - Bolts </summary>

This Macro is pretty self explanatory. It will look for the consumble in the selected characters inventory called "Bolts" and removed a usage of it by one. Useful for quickly removing bolts everytime they are fired.


```js
if (!actor) {
  ui.notifications.warn("You must select yourself.");
  return
}
console.log(actor)
let updates = [];
let consumed = "";
// Use Bolts
let item = actor.items.find(i=> i.name==="Arrows");

if (item.data.data.quantity.value < 1) {

  ui.notifications.warn(`${game.user.name} not enough ${name} remaining`);
} else {

  updates.push({"_id": item._id, "data.quantity.value": item.data.data.quantity.value - 1});
consumed += `${item.data.data.quantity.value - 1} arrows left<br>`;
}

if (updates.length > 0) {
  actor.updateEmbeddedEntity("OwnedItem", updates);
}
ChatMessage.create({
  user: game.user._id,
speaker: { actor: actor, alias: actor.name },
  content: consumed,
  type: CONST.CHAT_MESSAGE_TYPES.OTHER
});
```
</details>

<details>
  <summary> Distribute XP </summary>

The macro below will distribute XP to all selected tokens. The XP given will be based on the value entered in the dialog pop-up box when executed.

```js
let dialogContent =
  `<form>
    <p>XP Value: <input type="number" id="xp" style="width: 80px" value="0" /></p>
  </form>
      `;
let award = false;
new Dialog({
  title: "Award XP",
  content: dialogContent,
  buttons: {
    yes: {
      icon: "<i class='fas fa-check'></i>",
      label: "Award XP",
      callback: () => award = true
    },
    no: {
      icon: "<i class='fas fa-times'></i>",
      label: "Cancel",
    }
  },
  default: "yes",
  close: html => {
    if (award) {
      let xp = html.find("#xp")[0].value;

      let actors = canvas.tokens.controlled.map(t => t.actor).filter(a => a.data.type === "character");
      for (let actor of actors) {
        let value = Number(xp);
        let curxp = Number(actor.data.data.details.xp.value);
        actor.update({ 'data.details.xp.value': curxp + value });
      }
      let chatData = {
        user: game.user._id,
        speaker: ChatMessage.getSpeaker(),
        content: `${actors.map(a => a.name).join(', ')} have been awarded ${xp} XP.`

      }; ChatMessage.create(chatData, {});
    }
  }

}).render(true);
```
</details>

<details id="Craft-Item">
  <summary> Craft Item </summary>

This macro will allow you to roll the relevant craft checks required for crafting an item as per the craft in the PF2E Craft item rules.


``` js
let toChat = (content, rollString) => {
    let chatData = {
        user: game.user.id,
        content,
        speaker: ChatMessage.getSpeaker(),
    }
    ChatMessage.create(chatData, {})
    if (rollString) {
        let roll = new Roll(rollString).roll();
        chatData = {
            ...chatData,
            flavor: "Crafting Results",
            type: CONST.CHAT_MESSAGE_TYPES.ROLL,
            roll
          }
        ChatMessage.create(chatData, {})
    }
    
}


const handleCrits = (roll) => roll === 1 ? -10 : (roll === 20 ? 10 : 0);

let rollCrafting = (args) => {
    let {itmLevel, cra, charLevel, itmType, itmValue, charName, devinSight} = args;

    var roll = new Roll(`d20`).roll().total;
    var roll2 = new Roll(`d20`).roll().total;

    if (devinSight){
      console.log("Devin's Sight (Before) | Used roll :" + roll + ", Annex roll  :" +roll2);

      if (roll2 > roll) {
        roll = roll2;
     }

       console.log("Devin's Sight (After) | Used roll :" + roll + ", Annex roll  :" +roll2);
    }  

    var crit = handleCrits(roll);


    var DC = 0, taskLevel = charLevel, gp = 0;

    switch (itmLevel) {
      case 1:
        DC = 15;
        break;
      case 2:
        DC = 16;
        break;
      case 3:
        DC = 18;
        break;
      case 4:
        DC = 19;
        break;
      case 5:
        DC =20;
        break;
      case 6:
        DC = 22;
        break;
      case 7:
        DC = 23;
        break;
      case 8:
        DC = 24;
        break;
      case 9:
        DC = 26;
        break;
      case 10:
        DC= 27;
        break;
      case 11:
        DC = 28;
        break;
      case 12:
        DC = 30;
        break;
      case 13:
        DC = 31;
        break;
      case 14:
        DC = 32;
        break;
      case 15:
        DC = 34;
        break;
      case 16:
        DC = 35;
        break;
      case 17:
        DC = 36;
        break;
      case 18:
        DC = 38;
        break;
      case 19:
        DC = 39;
        break;
      case 20:
        DC = 40;
        break;
      default:
        DC = 14;
        break;

    }


    if (roll + crit + cra.value >= DC+10) taskLevel++;

    if (cra.rank === 4) {
      switch (taskLevel) {
        case 1:
          gp = 0.2;
          break;
        case 2:
          gp = 0.3;
          break;
        case 3:
          gp = 0.5;
          break;
        case 4:
          gp = 0.8;
          break;
        case 5:
          gp = 1;
          break;
        case 6:
          gp = 2;
          break;
        case 7:
          gp = 2.5;
          break;
        case 8:
          gp = 3;
          break;
        case 9:
          gp = 4;
          break;
        case 10:
          gp= 6;
          break;
        case 11:
          gp = 8;
          break;
        case 12:
          gp = 10;
          break;
        case 13:
          gp = 15;
          break;
        case 14:
          gp = 20;
          break;
        case 15:
          gp = 28;
          break;
        case 16:
          gp = 40;
          break;
        case 17:
          gp = 55;
          break;
        case 18:
          gp = 90;
          break;
        case 19:
          gp = 130;
          break;
        case 20:
          gp = 200;
          break;
        case 21:
          gp = 300;
          break;
        default:
          gp = 0.05;
          break;
      }
    } else if (cra.rank === 3) {
        switch (taskLevel) {
          case 1:
            gp = 0.2;
            break;
          case 2:
            gp = 0.3;
            break;
          case 3:
            gp = 0.5;
            break;
          case 4:
            gp = 0.8;
            break;
          case 5:
            gp = 1;
            break;
          case 6:
            gp = 2;
            break;
          case 7:
            gp = 2.5;
            break;
          case 8:
            gp = 3;
            break;
          case 9:
            gp = 4;
            break;
          case 10:
            gp= 6;
            break;
          case 11:
            gp = 8;
            break;
          case 12:
            gp = 10;
            break;
          case 13:
            gp = 15;
            break;
          case 14:
            gp = 20;
            break;
          case 15:
            gp = 28;
            break;
          case 16:
            gp = 36;
            break;
          case 17:
            gp = 45;
            break;
          case 18:
            gp = 70;
            break;
          case 19:
            gp = 100;
            break;
          case 20:
            gp = 150;
            break;
          case 21:
            gp = 175;
            break;
          default:
            gp = 0.05;
            break;
        }

    } else if (cra.rank === 2) {
        switch (taskLevel) {
          case 1:
            gp = 0.2;
            break;
          case 2:
            gp = 0.3;
            break;
          case 3:
            gp = 0.5;
            break;
          case 4:
            gp = 0.8;
            break;
          case 5:
            gp = 1;
            break;
          case 6:
            gp = 2;
            break;
          case 7:
            gp = 2.5;
            break;
          case 8:
            gp = 3;
            break;
          case 9:
            gp = 4;
            break;
          case 10:
            gp= 5;
            break;
          case 11:
            gp = 6;
            break;
          case 12:
            gp = 8;
            break;
          case 13:
            gp = 10;
            break;
          case 14:
            gp = 15;
            break;
          case 15:
            gp = 20;
            break;
          case 16:
            gp = 25;
            break;
          case 17:
            gp = 30;
            break;
          case 18:
            gp = 45;
            break;
          case 19:
            gp = 60;
            break;
          case 20:
            gp = 75;
            break;
          case 21:
            gp = 90;
            break;
          default:
            gp = 0.05;
            break;
        }

    } else if (cra.rank === 1){
         switch (taskLevel) {
          case 1:
            gp = 0.2;
            break;
          case 2:
            gp = 0.3;
            break;
          case 3:
            gp = 0.5;
            break;
          case 4:
            gp = 0.7;
            break;
          case 5:
            gp = 0.9;
            break;
          case 6:
            gp = 1.5;
            break;
          case 7:
            gp = 2;
            break;
          case 8:
            gp = 2.5;
            break;
          case 9:
            gp = 3;
            break;
          case 10:
            gp= 4;
            break;
          case 11:
            gp = 5;
            break;
          case 12:
            gp = 6;
            break;
          case 13:
            gp = 7;
            break;
          case 14:
            gp = 8;
            break;
          case 15:
            gp = 10;
            break;
          case 16:
            gp = 13;
            break;
          case 17:
            gp = 15;
            break;
          case 18:
            gp = 20;
            break;
          case 19:
            gp = 30;
            break;
          case 20:
            gp = 40;
            break;
          case 21:
            gp = 50;
            break;
          default:
            gp = 0.05;
            break;
        }
    }

    if (itmType === "rare") DC += 5;

    let message = `Starts crafting a ${itmType} item of level ${itmLevel}, supplying ${itmValue/2}gp... [[${roll}+${cra.value}]] ! </br> </br>`;

    if (roll + crit + cra.value >= DC+10) {
        toChat(`${message} Critical success ! Each additional day spent Crafting reduces the materials needed to complete the item by an amount of ${gp}gp. </br> ${charName} can also pay ${itmValue/2}gp to finish the crafting immediately or spend ${Math.ceil((itmValue/2)/gp)} additionnal days.`);
    } else if (roll+crit + cra.value >= DC) {
        toChat(`${message} It's a success. Each additional day spent Crafting reduces the materials needed to complete the item by an amount of ${gp}gp. </br> ${charName} can also pay ${itmValue/2}gp to finish the crafting immediately or spend ${Math.ceil((itmValue/2)/gp)} additionnal days.`,);
    } else if (roll + crit + cra.value < DC-10) {
        toChat(`${message} It's a critical failure... ${charName} fails to complete the item. ${charName} loses raw materials worth ${(itmValue/2)*0.1}gp but can salvage the remaining ${(itmValue/2)*0.9}gp. ${charName} must start over if he/she wants to try again.`);
    } else if (roll+crit + cra.value < DC) {
        toChat(`${message} It's a failure. ${charName} can salvage raw materials worth ${itmValue/2}gp. ${charName} must start over if he/she wants to try again.`);
    }
    
}

let applyChanges = false;
new Dialog({
  title: `Crafting`,
  content: `
    <div>Select an item you want to craft. Don't forget you need to possess the according formula in order to craft this item.<div>
    <hr/>
    <form>
      <div class="form-group">
        <label>Item level :</label>
        <input id="lvl-item" name="lvl-item" type="number"/>
      </div>
      <div class="form-group">
        <label>Item value (in GP) :</label>
        <input id="value-item" name="value-item" type="number"/>
      </div>
      <div class="form-group">
        <label>Rare item ?</label>
        <input id="rare-item" name="rare-item" type="checkbox" value="rare"/>
      </div>
      <div class="form-group">
        <label>Devin's Sight ?</label>
        <input id="fortune" name="fortune" type="checkbox" value="fortune"/>
      </div>
    </form>
    `,
  buttons: {
    yes: {
      icon: "<i class='fas fa-check'></i>",
      label: `Start crafting !`,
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
        var {cra} = actor.data.data.skills;
        var charLevel = actor.data.data.details.level.value;
        var charName = actor.data.name;
        let itmType = html.find('[name="rare-item"]')[0].checked ? "rare" : "common" ;
        let devinSight = html.find('[name="fortune"]')[0].checked;
        let itmLevel = parseInt(html.find('[name="lvl-item"]')[0].value) || 0;
        let itmValue = parseInt(html.find('[name="value-item"]')[0].value) || 0;

        console.log(itmType);

        if (itmLevel <= charLevel) {


          if (itmLevel >= 0 && itmLevel <= 20) {
            if (cra.rank >= 4) {
                    return rollCrafting({itmLevel, cra, charLevel, itmType, itmValue, charName, devinSight});
            } else if (cra.rank >= 3) {
                if (itmLevel < 16) {
                    return rollCrafting({itmLevel, cra, charLevel, itmType, itmValue, charName, devinSight});
              } else {
                ui.notifications.warn("Don't possess the sufficient proficiency to craft this !");
              }

            } else if (cra.rank >= 1) {
              if (itmLevel < 9) {
                    return rollCrafting({itmLevel, cra, charLevel, itmType, itmValue, charName, devinSight});
              } else {
                ui.notifications.warn("Don't possess the sufficient proficiency to craft this !");
              }
            } else {
              ui.notifications.warn("Isn't trained in Crafting, and can't craft stuff !");
            }
          } else ui.notifications.warn("Invalid item level !");
        } else ui.notifications.warn("Item level above character level !");
        return;
      }
    }
  }
}).render(true);
```

</details>


<details id="Earn-Income">
  <summary> Earn Income </summary>


```js

let toChat = (content, rollString) => {
    let chatData = {
        user: game.user.id,
        content,
        speaker: ChatMessage.getSpeaker(),
    }
    ChatMessage.create(chatData, {})
    if (rollString) {
        let roll = new Roll(rollString).roll();
        chatData = {
            ...chatData,
            flavor: "Earn Income Results",
            type: CONST.CHAT_MESSAGE_TYPES.ROLL,
            roll
          }
        ChatMessage.create(chatData, {})
    }
}

const handleCrits = (roll) => roll === 1 ? -10 : (roll === 20 ? 10 : 0);


let incomeValue = (taskLevel, charName, skillRank, skillMod, days) => {
    var DC = 0, gp = 0;
    var critFailure = false;

    var roll = new Roll(`d20`).roll().total;
    var crit = handleCrits(roll);

    // Creationg of the DC based on the taskLevel
    switch (taskLevel) {
      case 1:
        DC = 15;
        break;
      case 2:
        DC = 16;
        break;
      case 3:
        DC = 18;
        break;
      case 4:
        DC = 19;
        break;
      case 5:
        DC =20;
        break;
      case 6:
        DC = 22;
        break;
      case 7:
        DC = 23;
        break;
      case 8:
        DC = 24;
        break;
      case 9:
        DC = 26;
        break;
      case 10:
        DC= 27;
        break;
      case 11:
        DC = 28;
        break;
      case 12:
        DC = 30;
        break;
      case 13:
        DC = 31;
        break;
      case 14:
        DC = 32;
        break;
      case 15:
        DC = 34;
        break;
      case 16:
        DC = 35;
        break;
      case 17:
        DC = 36;
        break;
      case 18:
        DC = 38;
        break;
      case 19:
        DC = 39;
        break;
      case 20:
        DC = 40;
        break;
      default:
        DC = 14;
        break;
    }

    let message = `Starts a task of level ${taskLevel} during ${days} day(s)... [[${roll}+${skillMod}]] ! </br> </br>`;

    // Modify taskLevel based on success range
    if (roll + crit + skillMod >= DC+10) {
        taskLevel++;
    } else if (roll+crit + skillMod >= DC) {
        
    } else if (roll + crit + skillMod < DC-10) {
        critFailure = true;
    } else if (roll + crit + skillMod < DC) {
        taskLevel = 0;
    }

    // Calculate the amount of GP based on proficiency and the new "taskLevel"
    if (!critFailure) {
      if (skillRank === 4) {
        switch (taskLevel) {
          case 1:
            gp = 0.2;
            break;
          case 2:
            gp = 0.3;
            break;
          case 3:
            gp = 0.5;
            break;
          case 4:
            gp = 0.8;
            break;
          case 5:
            gp = 1;
            break;
          case 6:
            gp = 2;
            break;
          case 7:
            gp = 2.5;
            break;
          case 8:
            gp = 3;
            break;
          case 9:
            gp = 4;
            break;
          case 10:
            gp= 6;
            break;
          case 11:
            gp = 8;
            break;
          case 12:
            gp = 10;
            break;
          case 13:
            gp = 15;
            break;
          case 14:
            gp = 20;
            break;
          case 15:
            gp = 28;
            break;
          case 16:
            gp = 40;
            break;
          case 17:
            gp = 55;
            break;
          case 18:
            gp = 90;
            break;
          case 19:
            gp = 130;
            break;
          case 20:
            gp = 200;
            break;
          case 21:
            gp = 300;
            break;
          default:
            gp = 0.05;
            break;
        }
      } else if (skillRank === 3) {
          switch (taskLevel) {
            case 1:
              gp = 0.2;
              break;
            case 2:
              gp = 0.3;
              break;
            case 3:
              gp = 0.5;
              break;
            case 4:
              gp = 0.8;
              break;
            case 5:
              gp = 1;
              break;
            case 6:
              gp = 2;
              break;
            case 7:
              gp = 2.5;
              break;
            case 8:
              gp = 3;
              break;
            case 9:
              gp = 4;
              break;
            case 10:
              gp= 6;
              break;
            case 11:
              gp = 8;
              break;
            case 12:
              gp = 10;
              break;
            case 13:
              gp = 15;
              break;
            case 14:
              gp = 20;
              break;
            case 15:
              gp = 28;
              break;
            case 16:
              gp = 36;
              break;
            case 17:
              gp = 45;
              break;
            case 18:
              gp = 70;
              break;
            case 19:
              gp = 100;
              break;
            case 20:
              gp = 150;
              break;
            case 21:
              gp = 175;
              break;
            default:
              gp = 0.05;
              break;
          }
      } else if (skillRank === 2) {
          switch (taskLevel) {
            case 1:
              gp = 0.2;
              break;
            case 2:
              gp = 0.3;
              break;
            case 3:
              gp = 0.5;
              break;
            case 4:
              gp = 0.8;
              break;
            case 5:
              gp = 1;
              break;
            case 6:
              gp = 2;
              break;
            case 7:
              gp = 2.5;
              break;
            case 8:
              gp = 3;
              break;
            case 9:
              gp = 4;
              break;
            case 10:
              gp= 5;
              break;
            case 11:
              gp = 6;
              break;
            case 12:
              gp = 8;
              break;
            case 13:
              gp = 10;
              break;
            case 14:
              gp = 15;
              break;
            case 15:
              gp = 20;
              break;
            case 16:
              gp = 25;
              break;
            case 17:
              gp = 30;
              break;
            case 18:
              gp = 45;
              break;
            case 19:
              gp = 60;
              break;
            case 20:
              gp = 75;
              break;
            case 21:
              gp = 90;
              break;
            default:
              gp = 0.05;
              break;
          }
      } else if (skillRank === 1){
         switch (taskLevel) {
            case 1:
              gp = 0.2;
              break;
            case 2:
              gp = 0.3;
              break;
            case 3:
              gp = 0.5;
              break;
            case 4:
              gp = 0.7;
              break;
            case 5:
              gp = 0.9;
              break;
            case 6:
              gp = 1.5;
              break;
            case 7:
              gp = 2;
              break;
            case 8:
              gp = 2.5;
              break;
            case 9:
              gp = 3;
              break;
            case 10:
              gp= 4;
              break;
            case 11:
              gp = 5;
              break;
            case 12:
              gp = 6;
              break;
            case 13:
              gp = 7;
              break;
            case 14:
              gp = 8;
              break;
            case 15:
              gp = 10;
              break;
            case 16:
              gp = 13;
              break;
            case 17:
              gp = 15;
              break;
            case 18:
              gp = 20;
              break;
            case 19:
              gp = 30;
              break;
            case 20:
              gp = 40;
              break;
            case 21:
              gp = 50;
              break;
            default:
              gp = 0.05;
              break;
           }            
      } else if (skillRank === 0){
         switch (taskLevel) {
            case 1:
              gp = 0.02;
              break;
            case 2:
              gp = 0.04;
              break;
            case 3:
              gp = 0.08;
              break;
            case 4:
              gp = 0.1;
              break;
            case 5:
              gp = 0.2;
              break;
            case 6:
              gp = 0.3;
              break;
            case 7:
              gp = 0.4;
              break;
            case 8:
              gp = 0.5;
              break;
            case 9:
              gp = 0.6;
              break;
            case 10:
              gp= 0.7;
              break;
            case 11:
              gp = 0.8;
              break;
            case 12:
              gp = 0.9;
              break;
            case 13:
              gp = 1;
              break;
            case 14:
              gp = 1.5;
              break;
            case 15:
              gp = 2;
              break;
            case 16:
              gp = 2.5;
              break;
            case 17:
              gp = 3;
              break;
            case 18:
              gp = 4;
              break;
            case 19:
              gp = 6;
              break;
            case 20:
              gp = 8;
              break;
            case 21:
              gp = 8;
              break;
            default:
              gp = 0.01;
              break;
          }
      }
      
      if (roll + crit + skillMod >= DC+10) {
          toChat(`${message} It's a critical success ! ${charName} manages to earn ${gp}gp per day, for a final salary of ${(gp*days).toFixed(2)}gp!`);
      } else if (roll+crit + skillMod >= DC) {
          toChat(`${message} It's a success ! ${charName} manages to earn ${gp}gp per day, for a final salary of ${(gp*days).toFixed(2)}gp!`);
      } else if (roll+crit + skillMod < DC) {
          toChat(`${message} It's failure... ${charName} only manages to earn ${gp}gp per day, for a final salary of ${(gp*days).toFixed(2)}gp...`);
      }

    } else {
      toChat(`${message} It's a critical failure! ${charName} earns nothing for his/her work and is fired immediately. ${charName} can’t continue at the task. 
        ${charName}'s reputation suffers, potentially making it difficult for him/her to find rewarding jobs in that community in the future...`);
    }
}


let applyChanges = false;
if (actor) {
  if(actor.data.type === 'character') {
    new Dialog({
      title: `Earn Income`,
      content: `
        <div>Select a skill and a number of days in order to calculate your income. Remember you need to be at least Trained in a skill to Earn Income!
        </br></br> If Custom Task Level stays empty, the task level will be automatically calculated using your character level.<div>
        <hr/>
        <form>
          <div class="form-group">
            <label>Skill :</label>
            <select name="skill-used" id="skill-used">
              <option value="crafting">Crafting</option>
              <option value="performance">Performance</option>
              <option value="lore-trained">Lore (T)</option>
              <option value="lore-expert">Lore (E)</option>
              <option value="lore-master">Lore (M)</option>
              <option value="lore-legendary">Lore (L)</option>
            </select>
          </div>
          <div class="form-group">
            <label>Number of days :</label>
            <input id="days" name="days" type="number"/>
          </div>
          <div class="form-group">
            <label>Custom Task level :</label>
            <input id="tsk-lvl" name="tsk-lvl" type="number"/>
          </div>
          <div class="form-group">
            <label>Pathfinder Society ?</label>
            <input id="pfs" name="pfs" type="checkbox" value="pfs"/>
          </div>
        </form>
        `,
      buttons: {
        yes: {
          icon: "<i class='fas fa-check'></i>",
          label: `Earn Income`,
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
            var {cra} = actor.data.data.skills;
            var {prf} = actor.data.data.skills;
            var charLevel = actor.data.data.details.level.value;
            var charName = actor.data.name;
            var skillRank = 0, skillMod = 0, taskLevel = 0;
            let skillUsed = html.find('[name="skill-used"]')[0].value || "none";
            let days = parseInt(html.find('[name="days"]')[0].value) || 0;
            let pfs = html.find('[name="pfs"]')[0].checked;
            let customTaskLevel = parseInt(html.find('[name="tsk-lvl"]')[0].value)
            
            if (customTaskLevel) {
              taskLevel = customTaskLevel;
            } else {
              if (pfs) {
              if (charLevel >= 2) {
                taskLevel = charLevel - 2;
              } else taskLevel = 0;
            } else taskLevel = charLevel;
            }

            switch (skillUsed) {
              case "crafting":
                skillRank = cra.rank;
                skillMod = cra.totalModifier;
                break;
              case "performance":
                skillRank = prf.rank;
                skillMod = prf.totalModifier;
                break;
              case "lore-trained":
                skillRank = 1;
                skillMod = actor.data.data.abilities.int.mod + charLevel + 2;
                break;
              case "lore-expert":
                skillRank = 2;
                skillMod = actor.data.data.abilities.int.mod + charLevel + 4;
                break;
              case "lore-master":
                skillRank = 3;
                skillMod = actor.data.data.abilities.int.mod + charLevel + 6;
                break;
              case "lore-legendary":
                skillRank = 4;
                skillMod = actor.data.data.abilities.int.mod + charLevel + 8;
                break;
              default:
                skillRank = 0;
                skillMod = 0;
                break;Z
            }

            if (days) {
              if (skillRank) {
              incomeValue(taskLevel, charName, skillRank, skillMod, days);
              } else ui.notifications.warn("This character isn't trained in this skill !");
            } else ui.notifications.warn("You must work at least a day !");


            return;
          }
        }
      }
    }).render(true);
  } else if (actor.data.type !== 'character') ui.notifications.warn("You must select a playable character !");
} else ;
```

</details>
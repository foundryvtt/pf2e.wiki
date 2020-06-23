This section will contain information for Gamemasters

**Table of Contents**

[[_TOC_]]

## Macros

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

This Macro allows the GM to roll a selected kill from the selected token (NPC/PC)

```javascript
for (let token of canvas.tokens.controlled) {
  const actor = token.actor;
  const roll = new Roll("1d20 + @attributes.perception.value", actor.getRollData()).roll();
  roll.toMessage({flavor: `Privately rolled ${actor.name} Perception:`}, {rollMode: 'gmroll'});
}
```

</details>

<details id="Skill-Rolls-GM">
 <summary>Skill rolling</summary>

This macro will allow you to roll skill rolls for the selected target from your hotbar. Whether they are a PC or NPC.

```
let mustRoll;

let options = [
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
  let output = `<h2>${option.name}${dc !== undefined ? " (DC " + dc + ")" : ""}</h2>`;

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

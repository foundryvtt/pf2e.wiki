This section will contain information for Players

PF2E is a complex beast with a plethora of abilities, feats, and special powers which all have varying effects on the world. Thanks to the amazing efforts of the Pathfinder 2e dev community many of these have been automated and The Character Sheet does most of the heavy lifting for you.

Below you'll find a detailed guide on the character sheet, how to create a character, create custom content, and a section dedicated to community created macros that help bring additional functionality to your games. 

[[_TOC_]]

## The Character Sheet

### How to set up a character in PF2E
---

A short tutorial video showing how to set up the Iconic wizard, Ezren.

<div align="center">

[![](/uploads/8a248d92f1dc6059943decd8c3b4a2ec/image.png)](http://www.youtube.com/watch?v=reji55Tyh3o "Pf2e character setup")

</div>



## Character Creation FAQ

<details id="custom-proficiency">
  <summary>Q: How do I change proficiency for certain weapons? (bombs)</summary>

A: First, go to the skills tab on the character sheet (the hand) and scroll down to the martial proficiencies. Add a new one and give it an appropriate name, like Alchemist Weapons, then set the proficiency of the new type.

Then go to the equipment tab (the box) and edit the weapon (square and pencil icon). In the details tab set the topmost drop-down menu to the newly created proficiency.

In some cases, you can omit the first step and edit the proficiency from advanced to martial, or from martial to simple.

</details>

## Community Macros

Below you'll find Macros built by the community to automate, improve, or support many of the mechanics found in the PF2E Game System.

Please keep in mind that these are community made and any issues with them should not be reported to the PF2E Developers. 

If you are new to macros/scripts and don't know how to add them, no worries! It's really easy. 

To begin using any of the macros below just click on a blank space on your hotbar and you'll see a pop-up appear with your new blank macro! Just simply change the "type" to "Script" from the dropdown menu alongside it and paste the code blocks listed below on this page for the macro you wish to add. Click "save macro" and you're done!

Creating a New Macro             |  Pasting in the code block
:-------------------------:|:-------------------------:
![image](uploads/a8e44c7f361852e1bcc038cbfbbd9784/image.png) | ![image](uploads/7412b716b642a03c580eeea59e6ecb0a/image.png)

---

### Striking & Damage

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
(actor.data.data.actions ?? []).filter(action => action.type === 'strike').find(strike => strike.name === weapon)?.damage(event);
```
---
**Strike with Weapon (Critical)**

The Macro below will allow you to roll the damage of the "fist" strike listed on The Character Sheet.

**Note** To edit this to work with other weapons on your sheet, you simply need to change the name 'Fist' to the exact name of the weapon you wish to roll critical for.
``` js
let weapon = 'Fist';
(actor.data.data.actions ?? []).filter(action => action.type === 'strike').find(strike => strike.name === weapon)?.critical(event);
```
</details>
<details id="Adding-Bonus-Dice">
  <summary>Adding Bonus Dice</summary>
**Adding Bonus Dice**

The Macro below will show you the basic framework on how to add bonus dice to your actor (character) and then to include it in your damage rolls. We will use precise strike from the Swashbuckler as an example of this.

To do this is as a simple 4 step process.

1. First you need to determine the size of the dice you're attempting to add to your damage. Below is a small script that should be easy enough to understand. diceNumber is the size of your dice, die size is d6, etc, and so forth.
2. Run the script in a macro in your game with the desired token/actor selected with which you wish to apply this too.
3. Create a damage macro referring to the weapon's damage you wish to roll and select the Precise Strike dice that was previously added to your character.
4. You can now roll this macro with the custom dice from your hotbar.

Below are the example scripts to help get you started with adding custom bonus dice and how to roll them.



**Example script to add Precise Strike bonus dice to a character.**

``` js
actor.addDamageDice({
    selector: 'damage',
    name: 'Precise Strike',
    diceNumber: 1,
    dieSize: 'd6',
    category: 'precision',
    options: {
      all: ['Precise Strike']
    }
});
```

**Example Critical Damage macro using Precise Strike as bonus dice.**

```js
let weapon = 'Fist';
(actor.data.data.actions ?? []).filter(action => action.type === 'strike').find(strike => strike.name === weapon)?.critical(event, [`Precise Strike`]);
```

</details>

### Adding Custom Modifiers

There are a number of methods to add modifiers/Penalties as well as conditional modifiers/Penalties to the PC whether it be through the UI, Macros, or scripting it through the Rule Elements. Below we briefly lay out the framework for adding and removing them via Macros & via the Rule Elements UI.

<details id="custom-mods-via-script">
  <summary>Adding Custom Modifiers (using scripts (Old method))</summary>


To add extra rules that can be toggled on when using the optional "Shift" command roll you will need to add custom modifiers via scripts. Similar to how Bonus dice are added. The below example will add "Keen Eyes" to your character sheet as an optional bonus in the bonuses menu.


```js
actor.addCustomModifier('perception', 'Keen Eyes', 2, 'circumstance', { all: ['visual'] });
```

Another example of conditional modifiers is the short script below for Backstabber which will add +1 untyped damage to any damage rolls that contain the trait "Backstabber" and the target is flat-footed.

```js
actor.addCustomModifier('damage', 'Backstabber', 1, 'untyped', { all: ['backstabber', 'target:flatFooted'] });
```

Unlike adding custom modifiers to skills, however, you can't use the UI to remove bonuses to attack/damage rolls and will have to use a script so use these with caution. Below is an example of removing the backstabber custom modifier.

```js
actor.removeCustomModifier('damage', 'Backstabber')

```


</details>

<details id="custom-mods-via-rules">
  <summary>Adding Custom Modifiers (using Rule Elements)</summary>

Rules Element is a method of adding modular penalties/bonuses to your character through the use of custom rules assigned to items or objects in your game.

To enable rule elements browse to your "Configure Settings" on the settings tab denoted by cogwheels in the top right-hand corner.

Tick the "Advanced Rule Element UI" and Save Changes.

You show now see a new tab on almost every object/item/feat/spell etc in PF2E called "Rule". While this item is on your PC it will add its relevant bonuses in much the same way adding custom modifiers via script does.

**WARNING** These are still experimental and can break your character sheet. It's suggested you don't mess with these unless you know what you are doing (Or make backups of PCs).


Below is an example of adding the "Backstabber" trait via a rule element to your PC.

```js
{
    "key":"PF2E.RuleElement.FlatModifier",
    "selector":"damage",
    "label":"Backstabber",
    "value":2,
    "type":"untyped",
    "predicate":{
        "all":["target:flatFooted"],
        "any":["finesse", "agile", "ranged"]
    }
}
```
</details>

### Hotbarring Skills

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

```actor.data.data.skills.itm.roll(event);```

Medicine

```actor.data.data.skills.med.roll(event);```

Nature

```actor.data.data.skills.nat.roll(event);```

Occultism

```actor.data.data.skills.occ.roll(event);```

Performance

```actor.data.data.skills.prf.roll(event);```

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

This Macro is pretty self explanatory. It will look for a consumable in the selected character's inventory called "Bolts" and use and remove one of them. Useful for quickly removing bolts every time they are fired.


```js
if (!actor) {
  ui.notifications.warn("You must select yourself.");
}

let updates = [];
let consumed = "";
// Use Bolts
(async () => {
let item = actor.items.find(i=> i.name==="Bolts");

if(item === null) return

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
 })();
```
</details>

<details id="Craft-Item">
  <summary> Craft Item </summary>

This macro will allow you to roll the relevant craft checks required for crafting an item as per the craft in the PF2E Craft item rules.


``` js
(async () => {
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
 })();
```

</details>

<details id="Earn-Income">
  <summary> Earn Income </summary>

This macro will help automate the process of using the "Earn Income" action. An image of what to expect has been supplied below.


<p align="center"> ![image](uploads/4c9ead298efe9de8bc9a278440828a23/image.png) </p>

```js
(async () => {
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

let getDC = (level) => { // Création de DC en fonction du niveau
  let arrayDC = [14, 15, 16, 18, 19, 20, 22, 23, 24, 26, 27, 28, 30, 31, 32, 34, 35, 36, 38, 39, 40, 42, 44, 46, 48, 50]
    var DC = arrayDC[level];
  return DC;
}

let valueIncome = (skillRank, taskLevel) => {
  let arrayIncome = [
    [0.01,0.02,0.04,0.08,0.1,0.2,0.3,0.4,0.5,0.6,0.7,0.8,0.9,1,1.5,2,2.5,3,4,6,8,8],
    [0.05,0.2,0.3,0.5,0.7,0.9,1.5,2,2.5,3,4,5,6,7,8,10,13,15,20,30,40,50],
    [0.05,0.2,0.3,0.5,0.8,1,2,2.5,3,4,5,6,8,10,15,20,25,30,45,60,75,90],
    [0.05,0.2,0.3,0.5,0.8,1,2,2.5,3,4,6,8,10,15,20,28,36,45,70,100,150,175],
    [0.05,0.2,0.3,0.5,0.8,1,2,2.5,3,4,6,8,10,15,20,28,40,55,90,130,200,300],
  ]
  var GP = arrayIncome[skillRank][taskLevel];

  return GP;
}


let earnIncome = (taskLevel, charName, skillRank, skillMod, days) => {
    var DC = getDC(taskLevel), gp = 0;
    var critFailure = false;

    var roll = new Roll(`d20`).roll().total;
    var crit = handleCrits(roll);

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
      gp = valueIncome(skillRank, taskLevel);
      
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
          <div class="form-group">
            <label>PFS Experienced Smuggler ?</label>
            <input id="pfs-smug" name="pfs-smug" type="checkbox" value="pfs-smug"/>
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
            let pfsSmuggler = html.find('[name="pfs-smug"]')[0].checked;;
            let customTaskLevel = parseInt(html.find('[name="tsk-lvl"]')[0].value)
            
            if (customTaskLevel) {
              taskLevel = customTaskLevel;
            } else {
              if (pfsSmuggler) {
                taskLevel = charLevel - 1;
              } else if (pfs) {
                taskLevel = Math.max(charLevel - 2, 0);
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
              earnIncome(taskLevel, charName, skillRank, skillMod, days);
              } else ui.notifications.warn("This character isn't trained in this skill !");
            } else ui.notifications.warn("You must work at least a day !");


            return;
          }
        }
      }
    }).render(true);
  } else if (actor.data.type !== 'character') ui.notifications.warn("You must select a playable character !");
} else ;
 })()
```

</details>



<details id="Add-Basic-Actions">
  <summary>Add Basic Actions to Player Character Sheet</summary>

```js
if (actor) {
  const whitelist = ['Aid', 'Crawl', 'Delay', 'Drop Prone', 'Escape', 'Interact', 'Leap', 'Ready', 'Release', 'Seek', 'Sense Motive', 'Stand', 'Step', 'Stride', 'Strike', 'Take Cover'];
  game.packs.filter(p => p.metadata.entity === 'Item' && p.collection.includes('action')).forEach(async (p) => {
    const content = await p.getContent();
    for (const action of content.filter(a => whitelist.includes(a.name))) {
      await actor.createOwnedItem(action.data);
    }
  });
}
```

</details>

<details id="weapon-specialization">
  <summary>Remove obsolete Weapon Specialization</summary>

Before version 1.9.2, Weapon Specialization and Greater Weapon Specialization were not automated by the system and were provided by a macro on this page. The following macro will remove leftover modifiers from actors that used either Weapon Specialization macro prior to its automation.

```js
(async () => {
  await actor.removeCustomModifier('expert-damage', 'Weapon Specialization');
  await actor.removeCustomModifier('master-damage', 'Weapon Specialization');
  await actor.removeCustomModifier('legendary-damage', 'Weapon Specialization');
  await actor.removeCustomModifier('expert-damage', 'Greater Weapon Specialization');
  await actor.removeCustomModifier('master-damage', 'Greater Weapon Specialization');
  await actor.removeCustomModifier('legendary-damage', 'Greater Weapon Specialization');
})();
```
</details>
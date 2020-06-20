This section will contain information for Players

[[_TOC_]]

## The Character Sheet


## Macros

<details>
  <summary> Consumable Tracking - Bolts </summary>

```js
let updates = [];
let consumed = "";
// Use Bolts
let item = actor.items.find(i=> i.name==="Bolts");

if (item.data.data.quantity.value < 1) {

  ui.notifications.warn(`${game.user.name} not enough ${name} remaining`);
} else {

  updates.push({"_id": item._id, "data.quantity.value": item.data.data.quantity.value - 1});
consumed += `${item.data.data.quantity.value - 1} arrows left<br>`;
}

if (updates.length > 0) {
  actor.updateManyEmbeddedEntities("OwnedItem", updates);
}
ChatMessage.create({
  user: game.user._id,
speaker: { actor: actor, alias: actor.name },
  content: consumed,
  type: CONST.CHAT_MESSAGE_TYPES.OTHER
});
```
</details>

<details id="weapon-specialization">
  <summary>Weapon Specialization</summary>

```js
(async () => {
  await actor.addCustomModifier('expert-damage', 'Weapon Specialization', 2, 'untyped');
  await actor.addCustomModifier('master-damage', 'Weapon Specialization', 3, 'untyped');
  await actor.addCustomModifier('legendary-damage', 'Weapon Specialization', 4, 'untyped');
})();
```
</details>

<details id="greater-weapon-specialization">
  <summary>Greater Weapon Specialization</summary>

```js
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

<details id="toggle-rage">
  <summary>Toggle Rage</summary>

```js
(async () => {
  if (actor) {
    if ((actor.data.data.customModifiers['ac'] || []).some(modifier => modifier.name === 'Rage')) {
      await actor.removeCustomModifier('ac', 'Rage')
      if (token.data.effects.includes("systems/pf2e/icons/conditions-2/status_rage.png")) {
        token.toggleEffect("systems/pf2e/icons/conditions-2/status_rage.png")
      }
      ui.notifications.warn("Do not forget to remove any left-over temporary hit points if they have be granted by your Rage.");
    } else {
      const tmpHP = (actor.data.data.details.level.value + actor.data.data.abilities.con.mod);
      if (actor.data.data.attributes.hp.temp < tmpHP) {
        await actor.update({'data.attributes.hp.temp': tmpHP});
      }
      await actor.addCustomModifier('ac', 'Rage', -1, 'untyped');
      if (!token.data.effects.includes("systems/pf2e/icons/conditions-2/status_rage.png")) {
        token.toggleEffect("systems/pf2e/icons/conditions-2/status_rage.png")
      }
    }
  } else {
    ui.notifications.warn("You must have an actor selected or assigned.");
  }
})();
```
</details>
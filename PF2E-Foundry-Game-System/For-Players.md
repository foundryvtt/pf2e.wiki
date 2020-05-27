This section will contain information for Players

[[_TOC_]]

## The Character Sheet


## Macro's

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


**Untrained Improvisation**
```js
const actor = game.actors.entities.find(c => c.data.name === 'Actor Name Here');

const level = actor.data.data.details.level.value;
const modifier = level < 7 ? Math.floor(level / 2) : level;
const untrained = Object.values(actor.data.data.skills).filter((skill) => skill.rank === 0) ?? [];

(async function applyModifiers() {
  for (const skill of untrained) {
    await actor.removeCustomModifier(skill.name, 'Untrained Improvisation');
    if (modifier > 0) {
      await actor.addCustomModifier(skill.name, 'Untrained Improvisation', modifier, 'proficiency');
    }
  }
})();
```
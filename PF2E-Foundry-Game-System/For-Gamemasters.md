This section will contain information for Gamemasters

**Table of Contents**

[[_TOC_]]

## Macros
This Macro allows the GM to secretly roll perception for the selected tokens
```javascript
for (let token of canvas.tokens.controlled) {
  const actor = token.actor;
  const roll = new Roll("1d20 + @attributes.perception.value", actor.getRollData()).roll();
  roll.toMessage({flavor: `Privately rolled ${actor.name} Perception:`}, {rollMode: 'gmroll'});
}
```

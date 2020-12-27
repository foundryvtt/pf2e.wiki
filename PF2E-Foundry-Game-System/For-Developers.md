## Actor data update
Data updates happen through PF2EActor::prepareData(), so you can trace all the actor data prep logic from here. Because this gets triggered quite frequently and handles a full data update for the actor, this needs to be kept performant.

## Modifiers System
The modifiers system handles roll modifiers. The `PF2StatisticModifier` class is typically used to hold a set of modifiers and has logic to apply stacking rules. `PF2CheckModifier` is typically used to clone a `PF2StatisticModifier` object so as to not taint the original set of modifiers; this is for tweaking rolls as needed.

## Lifecycles
### Entity
```mermaid
graph TD;
  w4input[Waiting for User Input] --> input[User Input];
  input[User Input] --> socketMessage[modifyDocument socket message];
  socketMessage[modifyDocument socket message] --> Database;

  Database -- create --> _handleCreate;
  _handleCreate --> Constructor;
  Constructor --> init[_initialize];
  init[_initialize] --> prepareData;
  prepareData --> prepareEmbeddedEntities;
  prepareEmbeddedEntities --> _onCreate;
  _onCreate --> w4input;

  Database -- update --> _handleUpdate;
  _handleUpdate --> _onUpdate;
  _onUpdate --> prepareDataUpdate[prepareData];
  prepareDataUpdate --> render;
  render --> w4input;

  Database -- delete --> _handleDelete;
  _handleDelete --> _onDelete;
  _onDelete --> w4input;
```
## Actor data update
Data updates happen through PF2EActor::prepareData(), so you can trace all the actor data prep logic from here. Because this gets triggered quite frequently and handles a full data update for the actor, this needs to be kept performant.

## Modifiers System
The modifiers system handles roll modifiers. The `PF2StatisticModifier` class is typically used to hold a set of modifiers and has logic to apply stacking rules. `PF2CheckModifier` is typically used to clone a `PF2StatisticModifier` object so as to not taint the original set of modifiers; this is for tweaking rolls as needed.
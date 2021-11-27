This page documents ambiguities, contradictions, and other issues in the Pathfinder 2nd Edition rules that impact VTT implementation. Common rules misunderstandings are also listed here for easy reference. Most of what follows impact standard, live-table play as well, but the PF2e system developers must occasionally make decisions for the codebase that would otherwise be a GM's ad hoc judgment calls.

# Frequently Asked Questions from GMs and players

##### Q: I am using the [Free Archetype](https://2e.aonprd.com/Rules.aspx?ID=1333) variant rule and am trying to add the [Medic](https://2e.aonprd.com/Archetypes.aspx?ID=69) archetype's [Treat Condition](https://2e.aonprd.com/Feats.aspx?ID=2029) feat to an archetype feat slot. Why can't I do this in Foundry?

A: Treat Condition is an archetype _skill_ feat. From the Free Archetype rules (GMG pg. 194):

> The only difference between a normal character and a free-archetype character is that the character receives an extra class feat at 2nd level and every even level thereafter that they can use only for archetype feats.

Class feats are "special feats that only members of that class can access" (CRB pg. 68). Most archetype feats can serve in place of class feats: "Archetype feats you gain in place of a class feat are called archetype class feats" (CRB pg. 219). However (ibid.):

> Occasionally, an archetype feat works like a skill feat instead of a class feat. These archetype feats have the skill trait, and you select them in place of a skill feat, otherwise following the same rules above.
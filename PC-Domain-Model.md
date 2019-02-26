Throughout the process of creating and refining the domain model for the player character (PC), there have been quite a few changes to how the code is named and structured vs. how it's stated in the 5e book. This live page should describe the high-level details and reasons behind those decisions.

## Domain Model Diagram

```
                                +----------------+
                                |                +--------------------------------------------------+
                                |   Player       |                                                  v
             +------------------+   Character    +-------------------------------------+       +----+-----+
             |                  |   (PC)         |                                     |       |          |
             |                  |                +-------------------+                 |       | Backpack +------+
             |                  +-----+--------+-+                   |                 |       |          |      |
             |                        |        |                     |                 |       +----------+      |
             v                        v        +-------v             v                 |                         |
+------------+-----------+    +-------+-----+     +---------+     +--+-----------+     |       +-------------+   |
|                        |    |             |     |         |     |              |     |       |             |   |
|  Base                  |    |  Vocation   |     |  Race   |     |  Background  |     +------>+  Equipment  |   |
|                        |    |             |     |         |     |              |             |             |   |
|  5e: ability scores,   |    |  5e: Class  |     +----+----+     +-+------------+             +------+------+   |
|  proficiency bonus,    |    |             |          |            |                                 |          |
|  experince, etc.       |    +--+-----+----+          |            |                                 +----------+
|                        |       |     |               |            |                                 |
+------------------------+       |     |               |            |                                 v
                                 |     |               |            |                            +----+------+
                                 |     |               v            v                            |           |
              +--------------+   |     |      +--------+------------++                           |   Items   |
              |              |   |     |      |                      |                           |           |
              | Spellcasting +<--+     +----->+  Features            |                           +-----------+
              |              |                |                      |
              +--------------+                |  5e: racial traits,  |
                                              |  class features,     |
                                              |  background feature, |
                                              |  feats               |
                                              |                      |
                                              +----------------------+
```

## Player Character

The player character (PC) is comprised of a base, race, vocation, and background.

Using the base as the foundation, the PC is responsible for calculating all bonuses that the race, vocation, background, and equipment the PC has.

### Base

This comprises of the bare minimum statistics that a PC can be comprised of. Even if the PC was reincarnated to a completely different race, decided to change careers and multi-classed, or developed amnesia and forget her background - the base should remain constant.

After much refactoring, it was found that the following we part of the base:
* Base ability scores. These are usually rolled separately and rearranged to fit for a PC's vocation.
* Level. This is based on experience. This is deliberately separate from a vocation level, which is always the same or lower (in the case of multi-classing) than the character level.
* Proficiency bonus. Like a base level, the proficiency bonus is character-based and not vocation-based.

### Race

More-or-less a direct translation from the 5e rules. Besides a few edge cases, a race consists of racial traits.

While a PC may change races, this is an exceptionally rare case. It's very very likely that the PC will retire and/or die instead.

### Vocation

This refers to the 5e "class". In order to avoid confusion with the programming concept of a class, this concept is referred to as a "vocation".

By far one of the more complex components within the PC model. A vocation gains more features as the PC gains more experience. Certain vocations are able to cast spells, while other vocations simply gain more powerful features.

### Background

More-or-less a direct translation from the 5e rules. The easiest part of the model to create, as a background consists mostly of proficiencies and other character tidbits that don't affect statistics. The background also doesn't change once chosen.

### Spellcasting

A part of a vocation, spellcasting keeps track of the spells that a PC can cast, calculates bonuses and saving throws, and tracks spell slots. The vocation usually determines exactly how the spellcasting improves as the PC levels up.

### Features

In D&D Infinity, "features" refer to different parts of 5e. In 5e, these are known in different contexts: racial traits, class features, background feature, and feats.

Features simply give a PC some extra tidbit. Some features are more up to interpretation by the human player and DM, while other features mathematically affect the PC's statistics. Thus, all features have a name, description, and optionally extra metadata. Depending on what feature is available, the PC class may be altered slightly.

## Items

Items are an entirely separate entity from the PC model. Most items are considered simple objects, such as weight and price.

Special items include weapons, armor, and magical items - as PCs will very often interact with such items. Certain items are used for combat, while other items will drastically affect a PC's statistics.

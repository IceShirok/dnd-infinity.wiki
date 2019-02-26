Throughout the process of creating and refining the domain model for the player character (PC), there have been quite a few changes to how the code is named and structured vs. how it's stated in the 5e book. This live page should describe the high-level details and reasons behind those decisions.

## The PC Structure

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
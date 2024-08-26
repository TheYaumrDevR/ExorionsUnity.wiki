## Map Generation

* Maps consist of chunks of 16 * 16 * 256(height) blocks.
* The chunks are rendered by the YAUMR chunk rendering engine
* Chunks are defined in XML files with blocktypes and positions
* A map is an XML file containing chunk references in their map grid position

## Maps

* Maps are randomized to a certain degree every time they are created (In MMO mode they have a fixed layout which gets randomized every 30min).
* Maps have patches of tall grass. Caves have patches of mist / fog. Water has patches of deep water.
* The patches are guarded by a single enemy or a pack of enemies. The enemies can be wild Exorion or Controllers.
* Attempting to enter the patch will trigger a fight with the guarding pack of enemies.
* Once the guarding pack of enemies is defeated the game shows to the player which Exorions and items the patch contains.
* The player can then pick up the items or attempt to capture the Exorions.
* Once the patch is drained, it will not cause any wild encounters anymore.
* Patches contain more and rarer items the bigger and more powerful packs are defeated.
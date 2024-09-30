## Map Generation

* Map terrain consist of chunks of 16 * 16 * 256(height) blocks.
* The chunks are rendered by the YAUMR chunk rendering engine
* Chunks are defined in XML files with blocktypes and positions
* A map is an XML file containing chunk references in their map grid position
* Objects placed on top of the terrain, such as buildings or vehicles will be premodelled objects, loaded and inserted into the chunk externally.
* The chunk XML can have a reference to these predefined models with their placement coordinate
* Chunks also have walk, collision, water, encounter, NPC spawn, etc. tile information

## Maps

* Maps are randomized to a certain degree every time they are created (In MMO mode they have a fixed layout which gets randomized every 30min).
* Maps have patches of tall grass. Caves have patches of mist / fog. Water has patches of deep water.
* The patches are guarded by a single enemy or a pack of enemies. The enemies can be wild Exorion or Controllers.
* Attempting to enter the patch will trigger a fight with the guarding pack of enemies.
* Once the guarding pack of enemies is defeated the game shows to the player which Exorions and items the patch contains.
* The player can then pick up the items or attempt to capture the Exorions.
* Once the patch is drained, it will not cause any wild encounters anymore.
* Patches contain more and rarer items the bigger and more powerful packs are defeated.

## Gene Expression

* Exorion Stats can have a "Gene Expression %" from 0 to 20.
* The maximum "Gene Expression %" of all stats combined cannot exceed 50%.
* The "Gene Expression %" increases the power of the stat by the percentage. E.g. a base attack stat of "100" becomes "120" with a "Gene Expression %" of 20%.

## Potential Level

* Exorions have a Potential Level ranging from 1 to 100.
* The potential level is based on the area level of the area where the Exorion is found
* Exorions have the potential level of the area level they are found in
* When breeding Exorions the potential level of the offspring is the average of potential levels of the parents
* Exorions with higher potential level are more likely to roll higher Gene Values
* Exorions with higher potential level are more likely to roll higher tier affixes

## Gene Values

* Every Exorion has two Gene Values for each stat ranging from 0 to 47. 
* The higher numbered Gene Value for a stat is the dominant one and taken into account for calculations.
* A higher Gene Value for a stat causes that stat to be higher.
* When breeding an Exorion one of the two Gene Values for each stat is chosen at random to be inherited by the child from each parent.
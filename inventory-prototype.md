<h1>Inventory Prototype</h1>


The Inventory Prototype is a core mechanic of Seasons, as almost every other prototype/mechanic uses it in one way or another. The Inventory prototype has multiple functions that were implemented. It is used to store all the items the player gathers, and to help with other mechanics like crafting, destroying and cooking items. It can be found in all scenes of our project.

<h2>What we are trying to/have achieved</h2>
 - The inventory has slots, which are buttons that can have items added to them.
 - A slot with an item added to it has a stack, and the item has a type (using an enum). The reason for having a stack is so that if the item can stack, we can push multiple items onto that stack.
 - Slots can either be moved, used, or stacked.
  - Moving: A player can move items around in the inventory by left clicking the item, and moving the mouse around. The item can be moved to other UI's like the Crafting UI, Destroy UI, or Cooking UI.
  - Used: An item can be used by right-clicking the item.
  - Stacking: If 2 items are stackable, the player can select the item in the inventory, and drop it on the other item of the same type, creating a stack of the item.
 - Currently to toggle the backpack UI, the B key needs to be pressed. To add an item to the backpack, walk up to an item and press E.

<h2>Who worked on it</h2>
The inventory prototype was developed by Max, and Josh helped with moving the items creating a stack.
<h2>How long the prototype took to create</h2>
The core inventory mechanics (storing items) took 2-3 days to create, and about a week in total to get everything functioning correctly.
<h2>Decisions/Questions that arose from this prototype</h2>
We realized we could reuse the slot mechanic, and ended up applying it to the other UI's. Having multiple UI's displayed around the screen will be messy, so after creating these prototypes we decided it'd be easier to merge the Inventory/Crafting/Destroy UI into a singular, easy to use UI. 
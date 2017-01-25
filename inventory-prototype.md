<h1>Inventory Prototype</h1>

The Inventory Prototype is a core mechanic of Seasons, as almost every other prototype/mechanic uses it in one way or another. The Inventory prototype has multiple functions that were implemented. It is used to store all the items the player gathers, and to help with other mechanics like crafting, destroying and cooking items.

 - The inventory has slots, which are buttons that can have items added to them.
 - A slot with an item added to it has a stack, and the item has a type (using an enum). The reason for having a stack is so that if the item can stack, we can push multiple items onto that stack.
 - Slots can either be moved, used, or stacked.
  - Moving: A player can move items around in the inventory by left clicking the item, and moving the mouse around. The item can be moved to other UI's like the Crafting UI, Destroy UI, or Cooking UI.
  - Used: An item can be used by right-clicking the item.
  - Stacking: If 2 items are stackable, the player can select the item in the inventory, and drop it on the other item of the same type, creating a stack of the item.

<h1>Overview</h1>
This documentation is going to be fluid and ever changing. Most ideas will hopefully make it into the final game but depending on time things may be cut from the final game. Ideas marked with (?) are to show that these may be cut first or if we have extra time these may be implemented. This will be decided more into the prototyping phase of our build. Actual variables for features such as speed and time in our code for our mechanics will be decided in our balancing phase as these are things that will require play testing.

<h1>Team Pink</h1>
 - Shaye Mckay
 - Gavin Trebilcock
 - Max Newall
 - Josh Lieshout

<h1>SEASONS</h1>
Seasons is a game where you play as a character on a deserted island in the middle of the ocean with no other land in sight. You must survive the elements and prepare yourself for the cold winters and the hot summers ahead. Using the islands resources at your disposal you must make wise decisions on how to best spend your time as you might fall short of resources and supplies. Challenge yourself against your friends to see how long you can last!
<hr>
With Seasons we will create a survival game with economy based elements to create a fun and enjoyable game that will be fluid for each player but also challenging. By having a goal of trying to last as long as you can while the Winters get colder and the Summers get hotter will add a high challenge for players to compete against their friends to have the longest days lasted. How the player decides to prepare themselves throughout the game will decide how much risks they may take and also how much they may learn as they progress. We will not make everything obvious to the player and trail and error will be a good way of letting the player learn the game for themselves, giving that sense of achievement when they learn how things work.
<hr>
The main interactions that the player will have with the game is collecting resources and using them to their advantage in the game. Collecting resources through methods of fishing off the island, farming produce, and hunting and gathering will be fun and have a small amount of skill involved. Having small mechanics while doing these actions will make the interactions less streamlined and more in depth keeping the player entertained and not waiting around for the computer to just do the task for the player. The player will then need to use the resources that they have acquired wisely in order to beat the games main mechanic, surviving the conditions on the island. Harsh environments will be handed to the player through the changing seasons, Winter being the hardest season and Summer being easier, however both will have there challenges. The player will need to cook food and also purify and store water, this keeping the player fed and hydrated. The interactions to do these things will also not be as simple as clicking a button and waiting for the computer to do it for you. It will take a little skill and notion to make sure you are using the resources properly and not wasting them by ruining them. Examples of this being that your food can burn and your crops can wither. 
<hr>
As you reap the resources and rewards of the island it may react to how you go about doing this. If you fish too much food at a time the stocks of fish will take longer to replenish. Similar with birds this will also effect their populations. Fish populations fished on land will also effect the amount of fish in the water below to emphasize the risk of over fishing the populations. 
<hr>



<h1>Feature List</h1>
- Interactive tasks (mini game like interaction for fishing, cooking, making fire)
- Cycling Seasons (Summer, Winter)
 - Water colder in Winter (warmth meter)
 - Character needing water in Summer
- Crafting items
 - Blueprints/Scrolls that wash up on shore to guide the player
- Gathering items (fishing, farming)
 - Set traps for food
 - Journal for biggest catch etc (may be cut if not enough time)
 - Harvesting farm items also have a journal system that records the weight of the produce grown (small chance of getting 'giant' version of produce)
 - Crafting station
 - Bed (?)
- Survival Elements (hunger, thirst, warmth, sleep?)
 - Character shows emotions to show what is getting low, showing rather than telling
- Driftwood randomly washing on shore for fires (at least once per day)
- Tree drops seeds, but in winter this does not happen.
- Farms grow slower in winter
- Harder as the game goes along by creating shorter summers
- Leaderboard at end of game to show how well you did against other people
- Player has an inventory to store resources they have collected (10 slots?)

<h1>Major Challenges Between Seasons</h1>
Summer
- Player gets dehydrated quicker
- Birds and Fish are more plentiful
- Crops grow faster
- Crops wither faster

Winter
- Fish harder to catch
- Birds more scarce
- Nights are longer, days are shorter
- Crops take longer to grow
- Crops can get frostbite (?) 
- Player can get too cold if too far away from a heat source

<h1>Item List</h1>
Food/Consumables
- Fish (different types)
- Shellfish/Barnacles 
- Crops
 - Carrots(?)
 - Potatoes(?)
 - Pineapple
 - Strawberries
- Bird Meat
- Water

Material/Resources
- Driftwood
- Sticks (drops from tree)
- Seaweed
- Rocks/Stones
- Seeds (possible drop from birds and from the tree)
- Ice (created by leaving bucket of water out in winter)
- Sea Water


Tools
- Fishing Rod
- Fishing Bait?
- Traps 
- Rake/Plow/Spade
- Spear (possibly to throw at birds also?)
- When player receives a 'hint/blueprint' they get a bottle drop which they can use to store a small amount of water and drink from (?)

Craftables
- Fresh Water (needs to be boiled which takes time, or uses item that uses the sun *only works in summer* that purifies water)
- Fire
- Torch (can be used to help your crops grow at night)
- Fishing Rod
- Bucket 
- Fridge/Ice box (needs ice from winter season)
- Breathing Apparatus
- Flippers
- Blankets/Clothing
- Fertiliser
- Oven (Pizza Oven style)
- Barrels/Tanks for Water

<h1>Detailing Mechanics</h1>
Fishing
- Fishing spots are already created at the start of the game
- Have a button to press for casting a rod when near a fishing spot
- Have a random number generator that will decide when the player has a fish on the line
- Exclamation mark animation above players head when fish is on the line.
- Press cast button to pull the fish in
- Pulling the fish in will be one quick animation where the player flicks it onto land/into his bag
- Fish placed in inventory after being caught
- If fishing spots are fished too much then it will take more time to catch fish
- Player can dive down into the water to see the level of the fish population (?)

Farming
- Plots can be created anywhere on the island
- Plots are created with the rake/shovel/hoe
- Seeds can then be placed in plots
- Seeds need to be watered by a bucket filled with water
- Seeds will grow into plants over time (perhaps three stages of growth. seedling, half-grown, fully-grown?)
- If fully grown plants are left for too long they can wither
- Harvest/Remove Withered plants with rake/shovel/hoe
- Healthy plants will place the item in inventory when harvested

Swimming
- Can create items that make you swim faster/longer (flippers, breathing apparatus)
- Can harvest barnacles and shellfish off bottom of the ocean
- Can spear fish in the water (spears treated as if they were ammo, need to create more when ran out)
- Can fight 'boss' fish in the water (small chance of appearing, gives large food supply, perhaps special item)

Hunting
- Underwater
 - Hunt fish with spears
 - Spears can hit or miss
 - Spears degrade as you use them (hit or miss)
 - When a spear degrades, some of the spears ingredients can be retrieved (stick or something like that)

- Ground
 - Similar to underwater, throw spears at Birds
 - Can hit, miss, degrade

Cooking
- Interact with the fire to start fire (something like spam space bar?)
- Can cook/burn food if cooked too long
- When food is cooking, it will be indicated on the screen(?), so have to keep an eye on it so it doesn't burn
- Set times for cook/burn for each item of food
- Possibly cook multiple at once

Water Purifying
- Use bucket when on the edge of the island or standing in water to collect water into the bucket
- Player will need to craft a purifier, this will take time (recipe to be decided, using some power of sunlight to evaporate the water from the salt)
- Purifier will take a lot longer in Winter due to less sunlight
- Once water is purified the player can collect the drinking water with an empty bucket
- The player can craft a water tank to store the purified water inside for later use


<h1>NPC/Enemies List</h1>
- Fish
 - small generic fish
 - larger fish
 - big (boss) fish/sharks etc
- Birds

<h1>Animations</h1>
Player
- Running
- Jumping
- Diving
- Fishing
- Climbing
- Falling
- Idel
- Inspecting
- Emotions

Environmental
- Waves Bobbing
- Sun/Moon
- Fish
- Tree
- Branches/Leaves/Items Falling
- Clouds
- Seaweed

NPC
- Birds Flying
- Fish Swimming

<h1>Goals</h1>
- Make game interactive and enjoyable
- Keep the game balanced
- Multiple options for items/activities to utilize strategy
- Maximize content, rather than spamming useless content

<h1>Non Goals/Risks</h1>
- Game enjoyment relies heavily on economy/balance, dedicate time towards that
- Don't add pointless content that takes up lots of time

<h1>Target Audience/Demographic</h1>
- Anyone that enjoys survival and strategy games
- Young to Old

<h1>Characters</h1>
- Main character
- NPC's (Birds, fish)

<h1>Story</h1>
- Limited story, basically washes up on the shore and has to survive
- Receives messages in bottles that wash up on shore each day to explain how to survive (tutorial aspects)

<h1>Aesthetic</h1>
- Large part of the game, it is very important
- Having a nice and clean art style
- Obvious animations to give the player lots of visual feedback
- Pseudo 3D

<h1>Controls</h1>
- WASD for movement, b for backpack, use/craft e(?) or space.
- Mouse used for selecting items in backpack

<h1>Concept Drawings</h1>
![SeasonsSketch_TeamPink](/uploads/97b876ee362b12b34936aadd69ffcd71/SeasonsSketch_TeamPink.jpg)
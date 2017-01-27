<h1>Economy Prototype</h1>
<h2>Details</h2>
Who worked on this prototype? 
- Gavin Trebilcock

How long did this prototype take? 
- Majority of the week when time was available

What new questions arose from this prototype? 
- Questions related to more specifics regrading values that would be assigned to features in the game. But nothing is set in stone due to this being finalized in the balancing stage of our game.
 <hr>
This prototype was done on paper because to have a running prototype of this working would have to have all other prototypes running to get it to work. We have done rough estimations for what we expect to happen but will be fine tuned when it comes to the balancing stage of our project's build. This is somewhat of a theory layout of what we expect to happen in the first few days played in our game. We want the player to have two states in the game, imperfect and perfect.

<h1>Imperfect Player State</h1>
This is the state that the player will start off with. With no food to start cooking in the day and no cooked food or water to consume. In this state the player will aim to be improving themselves throughout the game to reach a more 'perfect' state. As they collect resources the player will improve the amount of food and water that they have available to consume to fill their hunger and thirst bars after each consecutive day. They will of course have to eat and drink while these days go by but the amount of food and water they have left over at the end of the day will increase as they go along. After 5 days we will aim to have the player in a perfect, if not near perfect state of playing. This is when winter will start.

<h1>Perfect Player State</h1>
When the player has large enough levels of food and water to last them the whole day without bringing their stocks to zero, this is when they will have reach a perfect state. 

<h1>The Theory</h1>
NOTE: You do not need to read all of these, if you would like to skip most of it and still get the idea, skip to the section where it outlined what they can achieve just before winter starts
<h3>Constants</h3>
- A day is 5 minutes long
- Each day is worth 10 points of hunger and 10 points of thirst(minus 1 every 30 seconds)
- The player can harvest a maximum of 4 crops per day (give 4 hunger restores for now)
- The player can cook a maximum of 24 fish per day
- The player can fish a maximum of 16 fish per day
- The player can purify 12 consumption's of water per day

<h3>Assumptions</h3>
- The player eats/drinks whenever they can
- The player will spend 1 minute walking around, setting things up and crafting items

<h1>Hypothetically</h1>
<h4>First Day</h4>
HUNGER
- On the first day lets say that they spend half their time fishing and then cooks & fishes the other half
 - Throughout the day they will have acquired 16 fish
 - They would have been able to cook 12 of those fish, and eaten 10 by the end of the day
 - Leaving them with 2 cooked fish and 4 raw fish
 - 4 crops harvested at the end of the day

THIRST
- They manage to craft a water purifier and purify water for the whole day
- Throughout the day they will have acquired 12 consumption's of water
- Drinking 10 of those during the day they will have 2 left

<h4>Second Day</h4>
HUNGER
- This day they will cook the 4 raw fish they have left and fish for the first half of the day and then fish and cook constantly the second half
 - Fish 16 fish
 - They have cooked 12 + 4(first half) + 2(from yesterday), and eaten 10 by the end of the day
 - Leaving them with 8 cooked fish and 4 raw fish
 - 4 crops harvested at the end of the day, leaving them with 8 crops harvested

THIRST
- Throughout the day they manage to purify another 12 consumption's of water
- Drinking 10 that day will leave them with 2 + 2(yesterday)

<h4>Third Day</h4>
HUNGER
- Same as the second day, 4 raw fish cooked in the first half giving them 12 cooked fish by the middle of the day
- Another 12 fish can be cooked in the second half of the day after getting more raw fish during the day.
 - Fish 16 fish 
 - Cooked 4(first half) + 12(second half) + 8(yesterdays effort), and eaten 10 by the end of the day
 - Leaving them with 14 cooked fish and 4 raw fish
 - 4 crops harvested at the end of the day, leaving them with 12 crops harvested

THIRST
- Throughout the day they manage to purify another 12 consumption's of water
- Drinking 10 that day will leave them with 2 + 4(yesterday)

<h4>Forth Day</h4>
HUNGER
- 4 raw fish cooked in the first half giving them 18 cooked fish by the middle of the day
 - Fish 16 fish 
 - Cooked 4(first half) + 12(second half) + 14(yesterdays effort), and eaten 10 by the end of the day
 - Leaving them with 20 cooked fish and 4 raw fish
 - 4 crops harvested at the end of the day, leaving them with 16 crops harvested

THIRST
- Throughout the day they manage to purify another 12 consumption's of water
- Drinking 10 that day will leave them with 2 + 6(yesterday)

<h4>Fifth Day</h4>
HUNGER 
- 4 raw fish cooked the first half giving them 24 cooked fish by the middle of the day
 - Fish 16 fish
 - Cooked 4(first half) + 12(second half) + 20(yesterdays effort), and eaten 10 by the end of the day
 - Leaving them with 26 cooked fish and 4 raw fish
 - 4 crops harvested at the end of the day, leaving them with 20 crops harvested

THIRST
- Throughout the day they manage to purify another 12 consumption's of water
- Drinking 10 that day will leave them with 2 + 8(yesterday)

<h1>Winter Starts</h1>
So by end of the fifth day they will have acquired...
- 10/10 Hunger
- 10/10 Thirst
- 26 Cooked Fish
- 20 Crops Harvested
- 4 Raw Fish 
- 10 Consumption's of Water
- During this time will have also crafted blankets/clothing to keep them warm
The player is now pretty well at a 'perfect' state
<hr>
If they do not catch any more fish or harvest anymore crops they will be able to last for 5 days, assuming they will still purify water in the day. They will still be able to catch fish but it will take a lot longer. After those 5 days it will be summer again, however they will have no eatable food left (if they did not harvest/catch anything) and will be back to an 'imperfect' state.
<hr>
Like I said at the start of this document, we want the player to start of with nothing, work their way up to being comfortable and then have the harshness of winter put them back to square one again creating this every changing level of risk and fun. 
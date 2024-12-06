Welcome to the Giant-Squares wiki!
Giant square: Survival Saga
Game Title
⦁	Giant Square: Survival Saga
Storyline
Giant Square puts you in control of a small green pixel trapped in a strange, hostile digital cavern. Terrified by dangerous red pixels, enemies that thurster out and overrun the player, this is an environment the player must survive while gathering blue artifacts strewn throughout the level. Not only do these upgrades give such crucial expansions but survival in this hazardous maze are available.
In the cavern, the player must evade the red pixels hell bent on getting them. The artifacts are never very far from danger and the more a player progresses in the environment, the more dangerous it is. Players must carefully manage their resources: health, energy, and strength to survive and to collect these artifacts. Not all can be restored to health, every time the player moves the energy decreases and artifacts are what can increase strength.
It’s also a puzzle and not just a place of peril. Each decision is critical, balancing the player's needs to collect artifacts, while also running from enemies. The enemies are quick, the environment is built to sustain edge of your seat player brain, making every move something to think about. The only way for those who pass through the maze with patience and pass through the enemies' traps will be to get the whole artifacts and win.
Collecting things in victory isn’t the main thing, it’s about outwitting the enemies and conquering the tests of the digital realm. The winners will only come from the most skillful and strategic players.
Features/Requirements
⦁	Player Attributes:
⦁	Health: De the player colliding with enemies will give me lower numbers, but the numbers can be restores again using items that you may have collected.
⦁	Energy: The player moves and the resource depletes where it needs careful management, as the resource regenerates while stationary.
⦁	Strength: A collection of specific items will increase, allowing the player to be less fragile.
⦁	Enemy Behavior:
⦁	Enemies move randomly across the level, creating unpredictable threats.
⦁	When the player collides with an enemy, health is reduced and if health reaches zero, game is lost.
⦁	Item Collection:
⦁	Located strategically near enemies, it juxtaposes items that need to be collected against the challenge of it.
⦁	Items contain either health restoration or strength enhancement, stored in inventory until 'used'.
⦁	Inventory System:
⦁	It allows player to store collected items and use at the right time by pressing a key (U).
⦁	This is just the amount of collected items displayed in inventory, for transparency of the player.
⦁	Health Bar:
⦁	A dynamic health bar changes color based on the player's health level: 
⦁	Green for high health.
⦁	Orange for medium health.
⦁	Red for critical health.
⦁	Sound Effects:
⦁	Background music loops continuously during gameplay.
⦁	Distinct sounds play for collecting items and taking damage from enemies.
⦁	Victory and Defeat Conditions:
⦁	Victory: Achieved by collecting all items in the level.
⦁	Defeat: Occurs if the player's health reaches zero.

Initial Design Documentation
Level Design
The game consists of a single level where:
⦁	The player starts at the bottom of the screen.
⦁	Enemies are distributed randomly across the level, moving unpredictably.
⦁	Collectible items are placed near enemies to add difficulty.
Class Diagram
Here is the UML Class Diagram used in the design phase:
+----------------+
|     Player     |
+----------------+
| health         |
| energy         |
| strength       |
| move()         |
| draw()         |
| use_item()     |
+----------------+
         |
         v
+----------------+
|     Enemy      |
+----------------+
| move()         |
| draw()         |
+----------------+
         |
         v
+----------------+
|     Item       |
+----------------+
| draw()         |
+----------------+
Use Case Diagram
+-------------------------------+
|         Use Case              |
+-------------------------------+
| Player collects items         |
| Player uses inventory items    |
| Player moves to avoid enemies |
| Enemies reduce player's health|
+-------------------------------+

Testing of Features
Manual Testing Grid
Feature	Test Method	Expected Result	Actual Result	Status
Player Movement	Arrow key inputs	Player moves in the corresponding direction	Player moves as expected	✅ Pass
Health Decrease on Collision	Collision with enemy	Player health decreases upon collision	Player health decreases as expected	✅ Pass
Energy Decrease on Movement	Hold arrow keys	Energy decreases while moving and regenerates when idle	Energy behavior matches the expected logic	✅ Pass
Item Collection	Move to item position	Item disappears and is added to inventory	Item is added to inventory correctly	✅ Pass
Item Effects	Press U after collecting	Item affects health or strength and removes from inventory	Health or strength increases as expected	✅ Pass
Enemy Movement	Observe random motion	Enemies move randomly	Enemies move randomly as designed	✅ Pass
Victory Condition	Collect all items	Game ends with a victory message	Victory condition triggers properly	✅ Pass
Defeat Condition	Lose all health	Game ends with a game-over message	Game-over condition triggers correctly	✅ Pass

Screenshots
⦁	Player and Enemies:
⦁	Shows the green box (player) navigating the level, avoiding red boxes (enemies).
 
⦁	Collecting Items:
⦁	Shows the player near a blue box (item) and the inventory count increasing upon collection.
 
⦁	Using Inventory Items:
⦁	Displays the player using a health item to restore health.
  
⦁	Health Bar Dynamics:
⦁	Shows the health bar changing colors based on health levels.
 
⦁	Victory Screen:
⦁	Displays the victory message upon collecting all items.
 
⦁	Defeat Screen:
⦁	Displays the game-over message upon losing all health.
 

Conclusion
Pixel Pursuit: Survival Saga fulfills all requirements for a 2D game, including a playable character with dynamic attributes, an inventory system for item collection and usage, challenging opposition mechanics, and defined victory and defeat conditions. With additional improvements such as animations, time limits, or more levels, the game could further engage players and provide a richer experience.

Pixel Pursuit: Survival Saga fulfills all requirements for a 2D game, including a playable character with dynamic attributes, an inventory system for item collection and usage, challenging opposition mechanics, and defined victory and defeat conditions. With additional improvements such as animations, time limits, or more levels, the game could further engage players and provide a richer experience.

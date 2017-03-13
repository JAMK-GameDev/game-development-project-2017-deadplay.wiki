# Level Gameplay
## Floor Objective
* Open the door!
With a switch, key or a rune

* Survive the onslaught
You must survive waves of incoming enemies for a given time. The generated map is very small

* Destroy the nest

## Floor Effects
### Negative
* Crawling Darkness
Light sources emit half as much light. P2 sees further than usual. 

* Damnation
Everything turns red and enemies deal more damage

### Positive
* Treasure Hunt
Increased chance of high-tier loot.

Floor effects also feature unique music.

## Interactable objects
### Core Features
* Chest
* Shrine
* Fountain

### Extension Features
* Anvil
* Sacrificial pit

## Chest 
Can contain the following:
* Weapons
* Key
* Mimic 

Chests also feature a tier system, however better chests have more locks and need more keys to be opened.

## Anvil 
Either improves equipment or restores its durability.

## Sacrificial Pit
Allows to throw away bad items to hope for a good effect. However, there is also a small chance of something bad happening.
* Damage Buff
* Upgrade Item
* HP and Mana restoration
* Monsters Spawn
* Nothing happens

## Trap Objects
Trap objects are tiles that can randomly spawn in a level and harm the player in different ways. A trap object can never be placed directly next to another trap object.

### Turret Towers
A turret that shoots projectiles and is positioned at a wall. It only shoots if it detects the player in a certain radius.

### Pentagram
Tiles with pentagrams on them, summoning enemies when crossing.

### Spike Traps
Can be detected with player 2 and are activated every time the player steps on the tile.

# Level Layout
## Coordinates
### Core Feature
Essentially, the game is not based on tiles but on “corners” (or pixels if you prefer). Every corner has a unique coordinate. The next bigger unit is a line, which consists of a corner and a direction (up or left). Tiles are the biggest structures and are surrounded by 4 lines. 
For the most part, Excel should suffice as visual editor for making levels. Working on a tile basis is convenient, however control over all 3 units will be required to have good control over the map.

### Examples:
Lines are required to make blockable terrain like cliffs or doors. Furthermore, some items like big chests may occupy 2 spaces, those objects can be placed on a line.
Corners are required when placing units that require 4 spaces (think of a big ogre or a Dragon).
Therefore, not all editing can be purely done in Excel, but some manual scripting and linking of lines and corners will be necessary. However, those things can be kept to a bare minimum.

### Extension Features
Lines can be further added with a “facing direction”. This could allow players to jump down from one side of a cliff, but not from the other one. 

# Environment
### Core Features
* Caverns 
* Constructed Caves

### Extension Features
* Bioluminescent Caves
* Hell
* Crystalline Caves
* Water Level

## Walls
Walls shield the rooms and corridors from the void that exists in the rest of the map. They have a 3D effect and stick out of the plane.

## Rooms
Rooms are pre-created templates which are connected by corridors. Rooms have places where enemies, chests and other items might spawn.

## Corridors
Corridors connect rooms with each other and are basically just straight lines. 

## Mini-Map

### Core Features
A camera sees the whole level from above and displays it on a small screen in the corner. The player is just a cross on the map.

### Extension Features
The map is abstracted as a sum of nodes which are connected by lines. The player is represented as colored elements in the graph.

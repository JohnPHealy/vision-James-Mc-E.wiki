Debated with self on whether to use 3D or 2D for game, decided 2D would be more suitable for working with a top-down perspective along with possibly being easier to implement the Sense mechanics.

Created blank background for ease of viewing while testing.

Created Player to test movement. Initially planned on having movement system similar to Darkwood with a WASD control system but decided against it, instead having the player move in a straight line to an area clicked on by the player.
Implemented movement code for player.
Attached a Circle Collider 2D to the player.
Attached a Physics 2D Raycaster to the Player for use for player sight.



Created wall tile.
Created Tilemap.
Implemented Tilemap Collider 2D.

Childed Camera to Player.

Created Stalker enemy.
Implemented code for chasing the player while within a set radius.
Attached Circle Collider 2D to prevent clipping.

Created Specter enemy.
Re-used code from Stalker.
Lowered Chase Radius & Speed.
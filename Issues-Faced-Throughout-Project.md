Upon the implementation of Enemy AI they were found to move towards wherever the Player was moving rather than after them.
After resolving this problem they began to move to the coordinates 0,0.
When this was fixed the enemy would rotate to face the player but not move.
After solving this issue the enemy worked perfectly fine, moving towards the player and attempting to collide with them.
After the implementation of a second type of enemy using the same script they ceased to function, instead moving towards 0,0 when within Detection Range, otherwise they completely ceased to function.
The prior issue remained even after the removal of the new enemy, there is no indicator of what is wrong whatsoever.
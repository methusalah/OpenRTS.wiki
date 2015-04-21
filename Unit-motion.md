# Unit motion
Beware, you enters into a dark place full of strange creatures...

The unit motion is achieved by two mechanisms that (are trying to) work together : 
- flow fields make the pathfinding possible
- steering machine ensure that units flows smoothly throught obstacles

A third actor interposes to prevent units to collide with each other and with terrain.

## Flowfields
Each time a unit need to reach a destination, it asks the map to build a flow field. The flow field contains, for each map tile, a movement vector. Then the unit as only to follow the flow at each step of it's walk to reach destination.

Flow fields have two main advantages : 
- only one computation for each destination, which is optimal for large groups to move
- flow is present everywhere, so a unit that have been pushed away can always retrieve its path (or a better one)

## Steering machine
the steering machine is called by a unit at every frame. This very sensitive piece of code decide wich vector to apply to the unit mover. There are many available behaviors : 
- follow the flow field
- separate from neighbors
- align with neighbors
- stick to neighbors
- brake to let pass neighbors
And many objectives : reach destination, ovoid obstacles, let pass others, swarm with the group, occupy available space, etc. The calibration of the code is subtle because all units are different in size, speed and objectives.

At this time, the steering machine only uses "folow flow field" and "separation" behaviors.

## Collision manager
Once the steering machine has decided which vector to apply, the Collision Manager check for the feasibility of the intended motion. If the mover will collide with an obstacle (terrain, solid trinket, holding ground unit), it seeks for a better vector to achieve a close movement.

The collision manager have a trying mechanism that allow a unit to find it's way throught a group of blocking units (ennemies or ally that are attaking and will not let pass). That mecahnism is not 100% reliable and a pathfinder may give better results for thoses local blockades.
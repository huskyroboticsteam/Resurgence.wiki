Pathfinding receives data from SLAM and determines the most efficient route to the destination coordinates.


this is the definition of Point henceforth:
struct Point
{
    int x;
    int y;
    int id;
}

The Point representing robot location will have id = 0

Pathfinding is divided into three different subgroups:
* Mapping: Receive SLAM data and construct a node-based representation of the world
* Pathing: Using data from Mapping, determine most efficient route to target
* Simulating: Represent data from both Mapping and Pathing visually

### Tasks
Map:
get slam data
map object, map object contains nodes, nodes are coordinates that
have edges that connect them to 4 other nodes
build map method
update map,
  adding information about obstacles
  update current location

Pather:
updated map, end point, current location
determine current target node
determine where to go based on current point and map
 determine where to go to get us closer to end goal
  using current location and node edges
drive straight until detect object


Pathing Algorithm description
Drive towards target GPS Coordinate
If see object from SLAM, 
utilizing navigation algorithm to go around object
continue driving to final destination while no object in sight
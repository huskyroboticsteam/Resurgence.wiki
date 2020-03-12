Pathfinding receives data from SLAM and determines the most efficient route to the destination coordinates.


this is the definition of Point henceforth: 
struct Point
{
    const float& x;
    const float& y;
};

The Point representing robot location will have id = 0
AR tags will have some other reserved IDs

Pathfinding is divided into three different subgroups:
* Mapping: Receive SLAM data and construct a node-based representation of the world
* Pathing: Using data from Mapping and GPS coordinate input, determine most efficient route to target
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
When AR tags are found, they will be loaded into map and we will need to 
determine end point relative to that

Pather:
Receive updated map, end point, current location
determine current target node using input from GPS and map
determine where to go based on current point and map
 determine where to go to get us closer to end goal
  using current location and node edges
drive straight until goal is reached
Activate AR team and run a searching routine
When map updates with goalposts, drive to goal/through goal


Pathing Algorithm description
Drive towards target GPS Coordinate
If see object from SLAM, 
utilizing navigation algorithm to go around object
continue driving to final destination while no object in sight

Compiling openCV stuff using g++:

Windows: g++ \`pkg-config --cflags opencv\` graphics.cpp -o graphics \`pkg-config --libs opencv\`

Mac: g++ \`pkg-config --cflags opencv4\` graphics.cpp -o graphics \`pkg-config --libs opencv4\` -std=c++14
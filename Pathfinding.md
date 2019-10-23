Pathfinding receives data from SLAM and determines the most efficient route to the destination coordinates.

### Tasks
Map:
//get slam data
//map object, map object contains nodes, nodes are coordinates that
// have edges that connect them to 4 other nodes
//build map method
//update map,
//  adding information about obstacles
//  creating new nodes
//  deleting old nodes?
//  update current location

Pather:
/updated map, end point, current location
//determine current target node
//determine where to go based on current point and map
// determine where to go to get us closer to end goal
//  using current location and node edges
//drive straight until detect object
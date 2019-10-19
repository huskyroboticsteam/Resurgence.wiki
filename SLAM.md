# SLAM code structure
Write here the relevant file names for the task and what each is for.
For each file also write the public functions headers and briefly describe how each of them should be implemented.

# Tasks

- Make a LIDAR simulator (with real or generated data)
- Conglomerate point cloud into objects
- Save objects onto map
- Merge objects that we see twice into single objects on map and adjust position
- Ignore points that are actually on the ground.

# Data formats for exchange

- LIDAR gives the Clusterer `std::vector<Polar2D>` (passed by const reference) of the points from a singe frame (a 360 degree scan). It will give the most recent frame and indicate whether a new frame is available or not.
- The Clusterer gives the map `std::vector<BoundingBox>` bounding boxes relative to the robot (in x, y) coordinates where y is towards the front of the robot, the map reconciles this with existing obstacles.
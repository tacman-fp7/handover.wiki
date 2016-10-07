# Description

This page collects ideas and workplan for in-hand localization project

# Structure (tentative)

The code can be divided in three main modules

1. `segmentation-module `(for object point cloud extraction)
2. `tactileAcquisition-module` (for tactile measurements acquisition everytime there's a new relative pose between the hand and the object)
3. `localization-module` (for object localization by using point cloud and tactile measurements)

## `segmentation-module`

* extract point cloud using disparity map
* it's possible to follow Tanis' heuristic for rejecting points belonging to the hand (it's better to generalize)
* point cloud to be sent and saved
* see how to filter the point cloud

## `tactileAcquisition-module`

* when the object is stable in the hand, tactile measurements should be collected
* localization module should be run every time new tactile measurements are available, by using last pose as initial condition


## `localization-module`

* tactile-localization to be engineered for this task
* tactile measurements & point cloud
* save the pose in a proper way (which frame?)
* down-sampling of the point cloud


# Description

This page collects ideas and workplan for in-hand localization project

# Structure (tentative)

The code can be divided in three main modules

1. `segmentation-module `(for object point cloud extraction)
2. `localization-module` (for object localization by using point cloud and tactile measurements)

## `segmentation-module`

* extract point cloud using disparity map ( `dispblobber`)
* hand removal through a probabilistic model of color hand (color filter, with offline learning)
* point cloud to be sent and saved
* other filters (?)

## `localization-module`

* tactile-localization to be engineered for this task
* tactile measurements & point cloud
* save the pose in a proper way (which frame?)
* down-sampling of the point cloud


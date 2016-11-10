# Description

This page collects ideas and workplan for in-hand localization project

# Structure (tentative)

The code can be divided in two main modules

1. `in-hand-segmentation-module `(for object point cloud extraction)
2. `localization-module` (for object localization by using point cloud and tactile measurements)

## `in-hand-segmentation-module` [work in progress]
* extract point cloud using disparity map ( `dispblobber`) 
* the point cloud can be filtered by:
    1.  **hand filter**: all points not belonging to a certain sphere around the hand position are discarded (robustness of point cloud extraction)
    2.  **gray filter:** points belonging to the hand are discarded (by using color information). _Possible extension_: to use a probabilistic map of the hand color
    3. **spatial filter**: discards points with low density
    4.  **volume filter**: selects points contained in a cylinder modelling the module graspable by the three fingers
* the filters can be enabled or not
* fingers positions are obtained from the kinematics: new function of [`iCubFinger::getChainJoints()`](https://github.com/robotology/icub-main/blob/devel/src/libraries/iKin/src/iKinFwd.cpp#L2103). More detailes about how to use `getChainJoints()` are available [here](https://github.com/robotology/QA/issues/152). Some examples of fingers poses are shown [at this page](https://github.com/tacman-fp7/handover/wiki/Starting-Point#fingers-positions).

### Code structure

A outline of the code structure is available [here](https://github.com/tacman-fp7/handover/issues/3#issuecomment-259714641)

* a unique module that **acquires data** (point clouds and tactile data) and **filters** them
* two modality: **online** (data are actually acquired) and **offline** (data are read from files)
* `thrift` service that puts together all the services provided by each module + services from online acquisition and filtering 


## `localization-module`

* tactile-localization to be engineered for **recognition** task
* tactile measurements & point cloud 
* save the pose in a proper way (**to be specified**)
* down-sampling of the point cloud


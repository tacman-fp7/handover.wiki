# Description

This page collects the weekly tasks to be accomplished before the following meeting.

## 1. before October, 18th

* Test which object the iCub is capable of  handling with fingers (e.g. rotating them).
* Analyze grasping properties.
* Study full and segmented point clouds on the object in the hand.
* Check that rotating the object using the wrist doesn't affect grasp stability

##2. before October, 25th 
* acquire point clouds with [`dispblobber`](https://github.com/robotology/segmentation/tree/master/dispBlobber)
 together with tactile data and kinematic information
* acquire probabilistic model of iCub hand colour
* test MUPF algorithm on acquired point clouds
* update grey filter with the probabilistic model
* install the ATI force sensors and use them to manage the different sensitivity of the fingertips 


##3. before November, 2nd
* new data acquisition (after vision-kinematics calibration)
* to use tactile data for segmentation
* how to weight differently tactile and vision measurements (weights, likelihoods, different regions)
* probabilistic model of hand colour (in parallel)
* test MUPF with acquired clouds (different set of measurements)
* how to work with difference in sensitivity of fingertips
* to modify GMM for handover task (new target pose, including arm and without changing in-hand object pose)

##4. before November, 11th
* data acquisition (after deth2kin)
* MUPF with two different covariances (vision and tactile)
* think about how to grasp the objects (graspIt or grasping planners?)
* train a new GMM with the aim of rotating the object
* deal with the difference of sensitivity of the fingertips

We collect here info on weekly tasks that are due on the following dates.

#### 1. Due on 18/10/2016
- [x] Test which objects the iCub is capable of handling with fingers (e.g. rotating them).
- [x] Analyze grasping properties.
- [x] Study full and segmented point clouds on the object in the hand.
- [x] Check that rotating the object using the wrist doesn't affect grasp stability

#### 2. Due on 25/10/2016
- [x] Acquire point clouds with [`dispblobber`](https://github.com/robotology/segmentation/tree/master/dispBlobber)
 together with tactile data and kinematic information. On going results are available in [#3](../issues/3#issuecomment-258155086).
- [x] Install the ATI force sensors and use them to manage the different sensitivity of the fingertips 

#### 3. Due on 02/11/2016
- [x] Use tactile data for segmentation.
- [x] How to weigh differently tactile and vision measurements (weights, likelihoods, different regions).
- [x] Investigate the problem of grasp stability when the forearm is rotated and, if needed, train a different GMM

#### 4. Due on 11/11/2016
- [x] Data acquisition with new `getChainJoints()`. Examples of point clouds acquired are available in [#1](../issues/1#issuecomment-255342167)
- [x] Test MUPF on data (with and without touch). Examples of pose estimation are available in [#10](../issues/10)
- [x] MUPF with two different covariances (vision and tactile).
- [x] Think about how to grasp the objects (graspIt or grasping planners?) (some ideas in [project #5](https://github.com/tacman-fp7/handover/projects/6)).
- [x] Train a new GMM with the aim of rotating the object (see [#8](../issues/8))
- [X] Deal with the difference of sensitivity of the fingertips (see [#6](../issues/6))

#### 5. Due on 25/11/2016
- [x] Intensive tests on point cloud acquisition, filtering and localization. (see [#12](https://github.com/tacman-fp7/handover/issues/12#issuecomment-259946124))
- [ ] Object recognition: how to launch more MUPFs in parallel (see [#11](https://github.com/tacman-fp7/handover/issues/11#issue-188008762))
- [x] Grasping pose approach (see [#15](https://github.com/tacman-fp7/handover/issues/15#issuecomment-262819697))
- [x] Annotate two models (see [#14](https://github.com/tacman-fp7/handover/issues/14#issuecomment-262818224))

#### 6. Due on 29/11/2016
- [x] Work on grasp with object in the first hand in a stable and fixed position  (see [#15](https://github.com/tacman-fp7/handover/issues/15#issuecomment-263835179))
- [x] Consider grasp with Roncone's work 
- [x] Have a look to Roncone's work (close chain: how to invert chain)

#### 7. Due on 05/12/2016
- [x] Pose selection (invert kinematics, see these [instructions](https://github.com/robotology/QA/issues/158)
- [x] Check Darmstadt tools
- [x] Design of experiments (Massimo) (see [#16](../issues/16))

#### 8. Due on 19/12/2016
- [x] Mission debriefing (issues [#16](https://github.com/tacman-fp7/handover/issues/16#issue-193354811) and [#17](https://github.com/tacman-fp7/handover/issues/17#issue-193362435))
- [x] Grasping pose selection (see #15 [on the robot](https://github.com/tacman-fp7/handover/issues/15#issuecomment-265692371) and [on the simulator](https://github.com/tacman-fp7/handover/issues/15#issuecomment-265756174))
- [x] Darmstadt to push their code 
- [x] Fix limits of coarse filter (see [#18](https://github.com/tacman-fp7/handover/issues/18#issue-193537216))
- [x] Check the status of the iCub in Darmstadt and test the stable grasp task (see [#16](../issues/16))

#### 9. Due on 10/01/2017
- [x] Test pose-selection with one hand (after data acquisition, see [#15](https://github.com/tacman-fp7/handover/issues/15#issuecomment-269458741))
- [x] Use and implement Roncone's theoretical work  - iKin also in pose-selection (updated results available at [#20](https://github.com/tacman-fp7/handover/issues/20#issuecomment-271331009))
- [x] Code refactoring (use both hands) (see [#23](../issues/23))
- [x] Improve thumb strength (see [#24](../issues/24))

#### 10. Due on 17/01/2017

- [x] Select objects (see [#14](https://github.com/tacman-fp7/handover/issues/14#issuecomment-272234345))
- [x] Test on the robot (see [#25](https://github.com/tacman-fp7/handover/issues/25))
- [x] Right hand as first hand

#### 11. Due on 24/01/2017

- [x] Approach strategy (two arms separately, rotate and move separately, way-points, increase distances , [see #27](https://github.com/tacman-fp7/handover/issues/27#issuecomment-273775015))
- [x] Tests on the robot ([see #25](https://github.com/tacman-fp7/handover/issues/25#issuecomment-274479906))
- [ ] Check automatically quality of blobs (if handover is correctly performed)
- [ ] Recognition 


#### 12. Due on 31/01/2017

 :x:  check if we can reach the waypoints by solving the closed-chain kinematics. The closed chain approach in the joints space with very small distances between the waypoints should be equivalent to a velocity control mode in the cartesian space 
- [x]  control all robot movements in the cartesian space

(discussion in [#29](https://github.com/tacman-fp7/handover/issues/29))

#### 13. Due on 09/01/2017

- [x] added basic `lua` script (commit [02fa9a1](https://github.com/tacman-fp7/handover/commit/02fa9a1e901dc28628e280d6fb5a7f31ac5f2b33))
- [ ] check all `iCubDarmstadt01` functionalities 
- [ ] test handover on `iCubDarmstadt01` (see [#29](https://github.com/tacman-fp7/handover/issues/28))
- [ ] test automatic selection of point clouds (see [#30](https://github.com/tacman-fp7/handover/issues/30))
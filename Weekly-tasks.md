We collect here info on weekly tasks that are due on the following dates.

#### 1. Due on 18/10/2016
- [x] Test which objects the iCub is capable of handling with fingers (e.g. rotating them).
- [x] Analyze grasping properties.
- [x] Study full and segmented point clouds on the object in the hand.
- [x] Check that rotating the object using the wrist doesn't affect grasp stability

#### 2. Due on 25/10/2016
- [x] Acquire point clouds with [`dispblobber`](https://github.com/robotology/segmentation/tree/master/dispBlobber)
 together with tactile data and kinematic information. On going results are available in [#3](../issues/3#issuecomment-258155086).
- [ ] Acquire probabilistic model of iCub hand colour.
- [ ] Test MUPF algorithm on acquired point clouds.
- [ ] Update **grey filtering** with the probabilistic model.
- [x] Install the ATI force sensors and use them to manage the different sensitivity of the fingertips 

#### 3. Due on 02/11/2016
- [ ] New data acquisition (after vision-kinematics calibration)
- [x] Use tactile data for segmentation.
- [x] How to weigh differently tactile and vision measurements (weights, likelihoods, different regions).
- [ ] Probabilistic model of hand colour (in parallel).
- [ ] Test MUPF with acquired clouds (different set of measurements).
- [ ] Deal with the difference of sensitivity of the fingertips.
- [x] Investigate the problem of grasp stability when the forearm is rotated and, if needed, train a different GMM

#### 4. Due on 11/11/2016
- [x] Data acquisition with new `getChainJoints()`. Examples of point clouds acquired are available in [#1](../issues/1#issuecomment-255342167)
- [ ] New data acquisition after **depth2kin** (is it necessary??)
- [x] Test MUPF on data (with and without touch). Examples of pose estimation are available in [#10](../issues/10)
- [x] MUPF with two different covariances (vision and tactile).
- [ ] Think about how to grasp the objects (graspIt or grasping planners?) (some ideas in [project #5](https://github.com/tacman-fp7/handover/projects/6)).
- [x] Train a new GMM with the aim of rotating the object (see [#8](../issues/8))
- [X] Deal with the difference of sensitivity of the fingertips (see [#6](../issues/6))

#### 5. Due on 25/11/2016
- [x] Intensive tests on point cloud acquisition, filtering and localization. (see [#12](https://github.com/tacman-fp7/handover/issues/12#issuecomment-259946124))
- [ ] Object recognition: how to launch more MUPFs in parallel (see [#11](https://github.com/tacman-fp7/handover/issues/11#issue-188008762))
- [ ] Grasping pose approach (see [#15](https://github.com/tacman-fp7/handover/issues/15#issuecomment-262819697))
- [x] Annotate two models (see [#14](https://github.com/tacman-fp7/handover/issues/14#issuecomment-262818224))
- [ ] Have a look to Roncone's work (close chain: how to invert chain)

#### 6. Due on 29/11/2016
- [ ] Grasp with object in the first hand in a stable and fixed position  (see [#15](https://github.com/tacman-fp7/handover/issues/15#issuecomment-263835179))
- [ ] Grasp with Roncone's work 
- [x] Have a look to Roncone's work (close chain: how to invert chain)

#### 7. Due on 05/12/2016
- [ ] Pose selection (invert kinematics, see these [instructions](https://github.com/robotology/QA/issues/158))
- [ ] Fix limits of coarse filter (enhanchement)
- [ ] Check Darmstadt tools
- [x] Design of experiments (Massimo) (see [#16](../issues/16))

#### 8. Due on 19/12/2016
- [ ] Mission debriefing (issues [#16](https://github.com/tacman-fp7/handover/issues/16#issue-193354811) and [#17](https://github.com/tacman-fp7/handover/issues/17#issue-193362435))
- [ ] Grasping pose selection (finalize code)
- [ ] Darmstadt to push their code 




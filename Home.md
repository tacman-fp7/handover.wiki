# Description

In this repository we collect all the code designed for the **handover** task.

# Pipeline (tentative)

A general pipeline for the handover is shown in the following figure:

<img src="https://github.com/tacman-fp7/handover/blob/master/wiki/handover-projects.png">

Each task in the pipeline has been tackled as a different project.

The final implemented pipeline is the following:

<img src="https://github.com/tacman-fp7/handover/blob/devel/wiki/handover-pipeline3.png">

1) The robot grasps the object with the first hand by using tactile stabilization. 
2) A set of 3D points of the object is acquired
and filtered. 
3) The point cloud is used by the localization algorithm for estimating the object pose. 
4) Thus, the pose for
the second hand which best satisfies to specific criteria is selected among a set of poses a-priori annotated on the object
model. 
5) Finally, both arms move and, once the second hand reaches the selected pose 
6) the second hand grasps the
object, which is contemporary released by the first hand.

## How to run the code

A short tutorial on how to run the module is in the [README.md](https://github.com/tacman-fp7/handover/tree/devel#handover).

More information are available in the following wiki pages:

- [How to use the stable grasp module interface](https://github.com/tacman-fp7/handover/wiki/How-to-use-the-stable-grasp-module-interface)
- [How to modify the set of objects](//github.com/tacman-fp7/handover/wiki/How-to-modify-the-set-of-objects)


More **how-to**-pages will be provided soon.


# Description

This page collects ideas for possible extensions of handover task.

## Design of `tactileAcquisition-module`

The  `tactileAcquisition-module`  could be used for tactile measurements acquisition **everytime** there's a new relative pose between the hand and the object.
In particular:

* when the object is stable in the hand, tactile measurements should be collected
* check if the pose has changed (checking executed actions and pressure values on  fingertips)
* `localization module` should be run every time new tactile measurements are available, by using last pose as initial condition

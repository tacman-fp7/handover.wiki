# Description

This page describes how to use the stable grasp module in the specific context of the handover task.

## How to run the module

* Make sure that the skin is enabled and check through `skinManagerGui` that:
  - the binarization filter is disabled,
  - the smooth factor is enabled and set to **0.5**,
  - the compensation gain and the contact compensation gain are set to **0.01** and **0**, respectively.
* Run `stableGrasp --from confHandover.ini --whichHand <whichHand> --whichICub <whichICub>`, where:
  - `<whichHand>` can be set to **left**/**right** (default is **left**),
  - `<whichICub>` can be set to **black**/**purple**/**darmstadt** (default is **darmstadt**).

## How to communicate with the module

* At startup the module opens a rpc port called `/stableGrasp/<whichHand>_hand/cmd:i` which accepts the following commands:
  - `grasp` runs the stable grasp task,
  - `open` stops the current task and opens the hand,
  - `set grip_strength <value>` sets the grip strength to the desired value (by default it is **60**),
  - `set min_force <value>` will set the minimum force that will be requested at each finger, it may be useful to deal with hysteresis
  - `set object_position <desiredPosition>` changes the object inclination, possible values for `<desiredPosition>` are **upright**/**inclined**,
  - `quit` closes the module,

This page details the progress of the force estimation using Gaussian processes.

# Proof of concept experiment

## Setup

### The components
* The Black iCub
* The force-cop-estimation module
* The ATI Nano-17 force/torque sensor

### Data collection procedure
1. The force torque sensor was used to apply arbitrary forces to random locations on the fingertip
2. A Gaussian process regression model was trained with
    * input: twelve taxel values
    * target: the magnitude of the resultant force from the force/torque data

## Results

### Left hand index finger random locations
![Left index finger random locations](https://cloud.githubusercontent.com/assets/10450269/19962909/4218654c-a1ba-11e6-94a6-445c7ce64b0f.png)

### Left hand index finger at the tip of the finger (taxel 7)
![Left index finger tip sensor](https://github.com/tacman-fp7/handover/blob/master/wiki/forceEstimation/proofOfConcept/leftIndexTip.png)



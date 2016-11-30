In order to quantitatively evaluate the stability performance of a given grasp strategy (with specific settings, such as sensitivity scale factors) we assign a quality score using the following method:

- We consider the 6 objects in the picture:

![stabilityscaleobjects](https://cloud.githubusercontent.com/assets/10046589/20210060/e8082986-a7f7-11e6-9caf-a8eb9add4ccb.jpg)
- for each object, we carry out 3 stable grasps
- at the end of each grasp we introduce a perturbation, which consists in shaking the hand by means of a sine wave signal sent as position reference to one of the wrist joints (amplitude 10 degrees, period 0.5 seconds, total duration 1.5 seconds)
- for each trial we give a score of 1 if the object doesn't move, a score of 0.5 if it moves without falling and a score of 0 if the object falls from the hand
- the final score is obtained summing up all the scores given at each trial (the maximum score is 18)

This score can be useful to compare the stability of different grasp strategies. For example, it can be used to compare different methods adopted to deal with the sensitivity issue at the fingertips.
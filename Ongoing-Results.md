## Dataset

soft objects, maybe coming from YCB object and model set.
Object selection (in progress):
* the following objects fell or moved most of times when stable grasps were performed and the forearm was rotated. Despite this, it is worth taking them into consideration because if the grasp stability will be improved they may become suitable for the handover task.

<p align=center>
![First subset of objects](https://github.com/tacman-fp7/handover/blob/master/wiki/objects/almost_stable_objects.jpg)
<p>

* the following objects rarely fell or moved when stable grasps were performed and the forearm was rotated. Specifically, the brown toy turned out to be the best one in these terms (due to its softness).

<p align=center>
![Second subset of objects (stable grasping)](https://github.com/tacman-fp7/handover/blob/master/wiki/objects/stable_objects.jpg)
<p>

## Fingers positions
In the following pictures, the robot hand (holding an object) is represented by a point cloud and the finger positions with three red points. A white circle highlights the thumb position. The pictures show three different views, in order to make clearer how the relative position between the cloud and the three points is.

We focus the attention on the thumb position, since it is the only finger not occluded by vision. But even the other two points representing the index and middle positions are consistent with the real poses.

<p align=center>
![](https://github.com/tacman-fp7/handover/blob/master/wiki/fingers-poses3.jpeg)
![](https://github.com/tacman-fp7/handover/blob/master/wiki/fingers-poses2.jpeg) 
![](https://github.com/tacman-fp7/handover/blob/master/wiki/fingers-poses1.jpeg)
<p>

## Filtered Point Clouds

Point cloud obtained after **hand-filter**:

<p align=center>
![](https://github.com/tacman-fp7/handover/blob/master/wiki/no-filter.jpeg)
<p>

Point cloud obtained after **gray-filter**. The selected points are coloured in blue: 

<p align=center>
![](https://github.com/tacman-fp7/handover/blob/master/wiki/gray-filter.jpeg)
<p>

Point cloud obtained after **spatial-filter**. The selected points are coloured in red:

<p align=center>
![](https://github.com/tacman-fp7/handover/blob/master/wiki/gray-spatial-filter.jpeg)
<p>

Point cloud after **volume-filter**. The selected points are coloured in yellow:

<p align=center>
![](https://github.com/tacman-fp7/handover/blob/master/wiki/all-filters.jpeg)
<p>
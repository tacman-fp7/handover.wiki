# Description

This page describes how to increase or modify the number of objects for the handover.

## Where to define the "dictionary"

You can associate a label to each object, i.e. a **dictionary**.
The dictionary is handled by the **in-hand localization** module.
In particular, you have to specify the dictionary in the relative [`config.ini`](https://github.com/tacman-fp7/handover/blob/devel/src/in-hand-localization/localizer/app/conf/config.ini#L7). The dictionary must be defined as a list of string:

```
dictionary         (domino, jello, soup, chips, cup, mustard)
```
## How to correctly set all the object models

### In-hand localization

In this module, we need to pass the algorithm the mesh model of each object.
At this aim, the user has to define all the object models in the [`config.ini`](https://github.com/tacman-fp7/handover/blob/devel/src/in-hand-localization/localizer/app/conf/config.ini) according to the index they have in the dictionary.

If the dictionary is:

```
dictionary         (domino, jello, soup, chips, cup, mustard)
```

the index associated to each object is:

```
domino -> 0; 
jello  -> 1;
...
```
Then, the user should specify the object model in the `config.ini` file as follows:

```
modelFile0    model-of-object-with-index-0
modelFile1    model-of-object-with-index-1
...
```

### Pose selection module
Once the object is selected in the in-hand localization module, this is automatically sent to and used also by the pose-selection module.
In order to correctly provide the files with the pose candidates for the object of interest, it's enough to rename all the files as follows:

- for example for object 0:
```
file containing the position candidates    -> positions0.off
file containing the orientation candidates -> orientation-<secondHand>0.txt
```



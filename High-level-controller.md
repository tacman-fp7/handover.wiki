# Description

This page contains information about the high level controller. Specifically, it shows its behavior when particular conditions occur. Only the case of three-finger grasp is taken into consideration.

# Definition

First a short definition. The high level controller (or supervisor) is a P.I.D. controller which coordinates the thumb, the index finger and the middle finger in order to achieve a desired grip strength `gs` and a desired hand position. This is done by controlling a variable `u` whose value determines the target references at the low level controllers in the following way:

`thumb_ref = gs - k'u`

`index_ref = middle_ref = (gs + k''u)/2`

where `k'` and `k''` are constants.

# Response to particular conditions

### The desired grip strength is too high

Being 'too high' means that at the equilibrium at least one of the three target forces at the fingertips cannot be reached through the action of the related low-level controller. For this reason, the maximum pwm is applied at that finger (saturation occurs). Despite this, the desired hand pose is still achieved, because the supervisor overcomes the lack of force by reducing the target force at the finger(s) which pushes in the opposite direction.

**Drawbacks**:
* the desired grip strength is not reached.
* the saturation effect may affect the controller performance.

### Presence of hysteresis

Let's call 'hysteresis threshold' the tactile reading at a fingertip in a given moment when no real force is applied. When the force reference at a specific finger goes below this threshold, the finger first reduces the force applied and then moves backward. When this happens to the index or middle finger, it detaches from the object until the hysteresis threshold goes back below the force reference. Conversely, if this happens to the thumb, it doesn't detach from the object because the index and middle fingers follow its movement. In addiction, the High level controller detects the hand pose error and promptly corrects the thumb backward movement by increasing the thumb force reference back over the hysteresis threshold, so that at the equilibrium the target hand position is always reached.

**Drawbacks**
* Index or middle finger: the detachment of the finger from the object may lead to instability.
* Even when the problem is suffered by the thumb, it may affect the controller performance.

### Different sensitivities of the fingertips

In case of different sensitivities between the index and the middle fingers, it simply happens that different real forces are applied by the two fingers (despite the target forces are always equal). Conversely, in case of different sensitivities between the thumb and one of the other fingers, the supervisor will take care of compensating such difference by properly controlling `u`.

**Drawbacks**:
* in the first case, the lack of force applied by the finger with the highest sensitivity might make the object fall (especially if long objects are used).
* in the first case, it is more likely that the finger with the highest sensitivity detaches from the object due to hysteresis (see section above), since the hysteresis effect typically grows with sensitivity.
* in the second case, in case of a considerable difference of sensitivity, the transition phase before the equilibrium may lead to instability.

### External force applied to a fingertip

If an external force is applied to a fingertip, the low-level controller "believes" that such force is actually applied to the object, so it sends less and less pwm to the motor. In case of index or middle finger, the finger may simply detach from the object. In case of the thumb the effect depends on how much force is applied: if a light force is applied, the thumb's backward movement is promptly counteracted by the high level controller, so nothing apparently happens; if a considerable force is applied, the high level controller may take time to counteract such movement, so the thumb may actually move backwards for a while before going back to the original position. In addiction, the counteraction process may imply a strong reduction of the force references at the index and middle fingers, so that one/both of them may detach from the object due to hysteresis. Everything goes back slowly to normal when there is no more external force applied.

**Drawbacks**
* Index or middle finger: the detachment from the object may lead to instability.
* Thumb: the object may move considerably and the index or/and middle fingers may detach from the object, leading to instability.

### Forearm rotation

If the forearm rotates around the axis parallel to itself (we now suppose 90 degrees) the effect is like if a constant external force is applied to the finger(s) below the object (see section above). So, at least one of the fingers below the object may move backwards (down), while the high level controller, in order to counteract this movement, may decrease too much the force reference at the finger(s) above the object, so that such reference goes below the hysteresis threshold and the finger(s) detaches from the object. The external force in this case is constant, so after a transient phase, a stable grasp can be performed only if 1) the finger(s) below the object has enough power to hold the object at the target hand position. 2) the finger(s) above the object at the equilibrium has a force reference that is greater than its hysteresis threshold.

**Drawbacks**
* The finger(s) above the object may detach from it, either during a transient phase or permanently.
* The object may move down and the hand position may be far from the target one, either during a transient phase or permanently.

### External force applied to the object
		
If an external force is applied to the object, the force reference at the finger(s) that can counteract such force is increased . If this external force is too high, the other finger(s) (pushing in the same direction of the external force) may detach from the object, because the high level controller make its force reference go below the hysteresis threshold.
		
**Drawbacks**
* The finger(s) pushing in the same direction of the external force may detach from the object, leading to instability.
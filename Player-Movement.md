**Script(s) Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs), [`GravityScaleScr.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/GravityScaleScr.cs)

Player movement in _Reboot_ is physics based, making use of Unity's [Rigidbody](https://docs.unity3d.com/ScriptReference/Rigidbody.html) physics system to move our roller skating television through the game world. There are several technical aspects of player movement detailed below. 

## Acceleration
_Functions:_ `MovePhysics`, `calcTargetVelocity`

Simple acceleration (when not drifting) is mapped directly to `rb.velocity`. The velocity value is clamped to a maximum velocity assigned to `arcadeData.maxVelocity` which can be altered from the Unity editor. 

When the player is not drifting, the velocity to be assigned to the rigidbody is set by multiplying the player object's forward by `arcadeData.targetVelocity`. This variable is accessible from the editor as well. 

### Calculating Target Velocity

`arcadeData.targetVelocity` is calculated every frame in `calcTargetVelocity`. This is done to give player movement smoother acceleration and deceleration. The target velocity functions as a varying maximum for the rigidbody velocity to move towards. Every physics update step, this target velocity is moved up or down based on whether the player's speed is above or below `arcadeData.localMaxVelocity`.

In cases where the player is accelerating, the target velocity is lerped toward `arcadeData.localMaxVelocity`. 

In cases where the player is decelerating, the target velocity is set to the minimum of either `arcadeData.targetVelocity` or `arcadeData.localMaxVelocity`.

## Alignment

_Functions:_ `AlignPlayerWithGround`, `JumpAlignRaycast`

Player alignment refers to the movement code that keeps our player rotated parallel to the bowl play space. Player alignment is utilized every physics step for standard, grounded alignment and alignment on descent from a jump. 

When either raycast hits successfully, the player transform is rotated from its current rotation to the rotation of the raycast hit's normal with a [spherical lerp](https://docs.unity3d.com/ScriptReference/Quaternion.Slerp.html). 

```
//Capture a rotation that makes player move in parallel with ground surface, lerp to that rotation
Quaternion targetRotation = Quaternion.FromToRotation(transform.up, hit.normal) * transform.rotation;

//Apply new rotation
transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime * 12.0f);
```

## Crouching

Crouching is a movement mechanic that is currently handled outside of the player movement script. Crouching is mapped to the B button and when the button is pressed, the player object's rigidbody is applied a downward force in the direction of the global down. The force value here is currently hard coded to a value of 100. 

## Drifting
_Functions:_ `startDrifting`, `stopDrifting`, `MovePhysics`, `TurnPhysics`

Drifting is mapped to the left bumper, and the mechanic is utilized by holding and releasing the button. Drifting also slows time by scaling down Unity's `Time.timeScale` by the value of `maxDriftTimeScale`. That variable is exposed in the Unity editor. 

When drifting starts, the time scale is decreased. When the player releases the left bumper, time scale is reset to the normal time scale of 1. 

In terms of physics, drifting effects turning and acceleration. When drifting, turn speed scales with the max speed of the player object. For acceleration, the player's current speed declines gradually as they drift. This is deceleration is defined by `driftSlowTimer`. `driftSlowTimer` is used to scale down `driftVelocity` which is then assigned to the player's rigidbody velocity.

When the player releases the left bumper, the player's velocity is snapped to the player's facing direction and multiplied by `driftVelocity.magnitude`.


## Jumping

_Functions_: `Jump`, `JumpLandRaycast`

Player input for jump is currently mapped to the A button. This input is stored in a boolean to determine if the jump code should run. 

If the player hits the A button while on the ground, `AddForceAtPosition()` is called on the player object's rigidbody. The force value is given by the variable `arcadeData.jumpForce` which can be altered from the Unity editor. Below is an snippet of the jump code found in `Jump()`. The jump sound _(link to sound wiki coming soon)_ is called from the same function.

The jump mechanic also makes use of a dedicated raycast to determine when the player has returned to the ground. When the raycast hits successfully, a landing sound is played. 

`rb.AddForceAtPosition(jumpVec, objTransform.position, ForceMode.Impulse);`


## Turning
_Functions_: `TurnPhysics`

Turning the player, when not drifting is achieved by calling `Transform.Rotate()`. A Vector3 is passed in with a y value containing player input multiplied by a rotation speed factor.

When drifting, the Vector3 passed into `Transform.Rotate()` is given a y value containing player input and a scaling rotation factor in order to allow for quicker turning when drifting. Below is the line that applies input into turning the player object.

`transform.Rotate(new Vector3(0f, turnFactor, 0f));`
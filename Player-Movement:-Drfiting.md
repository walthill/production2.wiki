**Script(s) Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs)

# Drifting
_Functions:_ `startDrifting`, `stopDrifting`, `MovePhysics`, `TurnPhysics`

Drifting is mapped to the left bumper, and the mechanic is utilized by holding and releasing the button. Drifting also slows time by scaling down Unity's `Time.timeScale` by the value of `maxDriftTimeScale`. That variable is exposed in the Unity editor. 

When drifting starts, the time scale is decreased. When the player releases the left bumper, time scale is reset to the normal time scale of 1. 

In terms of physics, drifting effects turning and acceleration. When drifting, turn speed scales with the max speed of the player object. For acceleration, the player's current speed declines gradually as they drift. This is deceleration is defined by `driftSlowTimer`. `driftSlowTimer` is used to scale down `driftVelocity` which is then assigned to the player's rigidbody velocity.

When the player releases the left bumper, the player's velocity is snapped to the player's facing direction and multiplied by `driftVelocity.magnitude`.


**Scripts Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs)

# Acceleration
_Functions:_ `MovePhysics`, `calcTargetVelocity`

Simple acceleration (when not drifting) is mapped directly to `rb.velocity`. The velocity value is clamped to a maximum velocity assigned to `arcadeData.maxVelocity` which can be altered from the Unity editor. 

When the player is not drifting, the velocity to be assigned to the rigidbody is set by multiplying the player object's forward by `arcadeData.targetVelocity`. This variable is accessible from the editor as well. 

### Calculating Target Velocity

`arcadeData.targetVelocity` is calculated every frame in `calcTargetVelocity`. This is done to give player movement smoother acceleration and deceleration. The target velocity functions as a varying maximum for the rigidbody velocity to move towards. Every physics update step, this target velocity is moved up or down based on whether the player's speed is above or below `arcadeData.localMaxVelocity`.

In cases where the player is accelerating, the target velocity is lerped toward `arcadeData.localMaxVelocity`. 

In cases where the player is decelerating, the target velocity is set to the minimum of either `arcadeData.targetVelocity` or `arcadeData.localMaxVelocity`.

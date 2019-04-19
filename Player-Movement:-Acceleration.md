**Scripts Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs)

# Acceleration
_Functions:_ `MovePhysics`, `calcTargetVelocity`

Simple acceleration (when not drifting) is mapped directly to `rb.velocity`. The velocity value is clamped to a maximum velocity assigned to `arcadeData.maxVelocity` which can be altered from the Unity editor. 

When the player is not drifting, the velocity to be assigned to the rigidbody is set by multiplying the player object's forward by `arcadeData.targetVelocity`. This variable is accessible from the editor as well. 

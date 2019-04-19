**Script(s) Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs), [`GravityScaleScr.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/GravityScaleScr.cs)

Player movement in _Reboot_ is physics based, making use of Unity's [Rigidbody](https://docs.unity3d.com/ScriptReference/Rigidbody.html) physics system to move our roller skating television through the game world. There are several technical aspects of player movement detailed below. 

## Player Movement: Acceleration
_Functions:_ `MovePhysics`, `calcTargetVelocity`


## Alignment
_Functions:_ `AlignPlayerWithGround`, `JumpAlignRaycast`


## Crouching


## Drifting
_Functions:_ `startDrifting`, `stopDrifting`, `MovePhysics`, `TurnPhysics`

## Jumping
_Functions_: `Jump`, `JumpLandRaycast`

## Turning
_Functions_: `TurnPhysics`
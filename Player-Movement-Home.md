**Script(s) Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs), [`GravityScaleScr.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/GravityScaleScr.cs)

Player movement in _Reboot_ is physics based, making use of Unity's [Rigidbody](https://docs.unity3d.com/ScriptReference/Rigidbody.html) physics system to move our roller skating television through the game world. There are several technical aspects of player movement detailed below. 

## [Acceleration](https://github.com/walthill/production2/wiki/Player-Movement:-Acceleration)
_Functions:_ `MovePhysics`, `calcTargetVelocity`


## [Alignment](https://github.com/walthill/production2/wiki/Player-Movement:-Alignment)
_Functions:_ `AlignPlayerWithGround`, `JumpAlignRaycast`


## [Crouching](https://github.com/walthill/production2/wiki/Player-Movement:-Crouching)


## [Drifting](https://github.com/walthill/production2/wiki/Player-Movement:-Drifting)
_Functions:_ `startDrifting`, `stopDrifting`, `MovePhysics`, `TurnPhysics`

## [Jumping](https://github.com/walthill/production2/wiki/Player-Movement:-Jumping)
_Functions_: `Jump`, `JumpLandRaycast`

## [Turning](https://github.com/walthill/production2/wiki/Player-Movement:-Turning)
_Functions_: `TurnPhysics`
**Script(s) Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs)

## Jumping

_Functions_: `Jump`, `JumpLandRaycast`

Player input for jump is currently mapped to the A button. This input is stored in a boolean to determine if the jump code should run. 

If the player hits the A button while on the ground, `AddForceAtPosition()` is called on the player object's rigidbody. The force value is given by the variable `arcadeData.jumpForce` which can be altered from the Unity editor. Below is an snippet of the jump code found in `Jump()`. The jump sound _(link to sound wiki coming soon)_ is called from the same function.

The jump mechanic also makes use of a dedicated raycast to determine when the player has returned to the ground. When the raycast hits successfully, a landing sound is played. 

```C#
rb.AddForceAtPosition(jumpVec, objTransform.position, ForceMode.Impulse);
```

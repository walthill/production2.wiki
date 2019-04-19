**Script(s) Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs), 

# Alignment

_Functions:_ `AlignPlayerWithGround`, `JumpAlignRaycast`

Player alignment refers to the movement code that keeps our player rotated parallel to the bowl play space. Player alignment is utilized every physics step for standard, grounded alignment and alignment on descent from a jump. 

When either raycast hits successfully, the player transform is rotated from its current rotation to the rotation of the raycast hit's normal with a [spherical lerp](https://docs.unity3d.com/ScriptReference/Quaternion.Slerp.html). 

```C#
//Capture a rotation that makes player move in parallel with ground surface, lerp to that rotation
Quaternion targetRotation = Quaternion.FromToRotation(transform.up, hit.normal) * transform.rotation;

//Apply new rotation
transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime * 12.0f);
```

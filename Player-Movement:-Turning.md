**Script(s) Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs)

## Turning
_Functions_: `TurnPhysics`

Turning the player, when not drifting is achieved by calling `Transform.Rotate()`. A Vector3 is passed in with a y value containing player input multiplied by a rotation speed factor.

When drifting, the Vector3 passed into `Transform.Rotate()` is given a y value containing player input and a scaling rotation factor in order to allow for quicker turning when drifting. Below is the line that applies input into turning the player object.

```C#
transform.Rotate(new Vector3(0f, turnFactor, 0f));
```
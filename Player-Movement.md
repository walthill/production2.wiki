Player movement in _Reboot_ is physics based, making use of Unity's [Rigidbody](https://docs.unity3d.com/ScriptReference/Rigidbody.html) physics system to move our roller skating television through the game world. There are several technical aspects of player movement detailed below.

## Acceleration

## Alignment

## Crouching

## Drifting

## Jumping

## Turning

Turning the player, when not drifting is achieved by calling `Transform.Rotate()`. A Vector3 is passed in with a y value containing player input multiplied by a rotation speed factor.

When drifting, the Vector3 passed into `Transform.Rotate()` is given a y value containing player input and a scaling rotation factor in order to allow for quicker turning when drifting.
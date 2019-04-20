**Script(s) Referenced:**[`PlayerSpeedSurface.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSpeedSurface.cs), [`SpeedSurfaceBoi.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedSurfaceBoi.cs), [`SpeedSurfaceScript.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedSurfaceScript.cs), [`SpeedGate.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedGate.cs), [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs),[`SpeedThresholdBoi.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedThresholdBoi.cs)

Speed Surfaces in *Reboot* are a rectangle consisting of a charge surface and a release surface. They provide a passive speed boost when the player is on the charge surface and an active boost if the player correctly presses X on the charge surface and releases it on the release surface. Additionally they are gated by the players maximum speed threshold.

![](https://i.imgur.com/wtUW9kY.png)

## Speed Boost
The active and passive speed boost are both controlled by [`PlayerSpeedSurface.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSpeedSurface.cs). This script detects when the player is going over a speed surface and if they are pressing X. It interacts with [`SpeedThresholdBoi.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedThresholdBoi.cs) to check if the speed surface is within the players maximum speed threshold and [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs) to actually boost the player

## Player Speed Surface
[`PlayerSpeedSurface.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSpeedSurface.cs)
This script is attached to the player and detects the players interaction with the speed surfaces

**Designer Variables**

`float boostMultiplier`- How much of a boost the player gets from successfully completing the speed surface

`float passiveBoostMultiplier`- How much of a passive speed boost the player gets on the speed surface.

## Speed Surface Boi
[`SpeedSurfaceBoi.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedSurfaceBoi.cs) This script is attached to an empty game object in the level scene to track all speed surfaces and update all [`SpeedSurfaceScript.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedSurfaceScript.cs) scripts

**Public Functions**

`updateSpeedLevel(SpeedChannel newSpeed)` - Called when the speed channel changes to update which speed surfaces are active.

## Speed Surface Script
[`SpeedSurfaceScript.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedSurfaceScript.cs) This script is attached to every speed surface and controls the required speed. It also tracks whether the speed surface is enabled.

**Designer Variables**

`SpeedChannel speedRequired` - Sets the required speed channel to use the speed surface.

**Public Functions**

`public void setActive(SpeedChannel maxSpeed)` - Given the current max speed, enable the speed channel if it is more than the required speed

## Speed Gate
[`SpeedGate.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedGate.cs)
Attached to the charge surface, used to communicate the required speed to the [`PlayerSpeedSurface.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSpeedSurface.cs) script

**Public Variables**

`public SpeedChannel speedRequired` - This is set by the [`SpeedSurfaceScript.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedSurfaceScript.cs)
 and checked by the [`PlayerSpeedSurface.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSpeedSurface.cs) script

## Speed Threshold Boi
[`SpeedThresholdBoi.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SpeedThresholdBoi.cs)
This script controls the players speed threshold and is used to check whether a speed surface is valid or not.

**Relevant Public Functions**

`public bool canUseSpeedSurface(SpeedChannel surfaceChannel)` - Checks if the given surface channel is less than or equal to the players max speed channel

`public SpeedChannel getMaxSpeedChannel()` - Returns the players max speed channel

`public bool checkSpeedThreshold(SpeedChannel speedRequired)`- Checks if the given speed channel is equal to the players current speed channel and is currently unused

`public void speedBoost(float boostAmount, SpeedChannel surfaceChannel)` - Applies the given speed boost to the player and checks if they should move to the next speed threshold

`public void minorSpeedBoost(float boostAmount, SpeedChannel surfaceChannel)`- Applies the given speed boost to the player *without* moving them to the next speed threshold.

## Player Skate Movement
[`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs) - This script controls the actual boost and changes to players move speed.

**Relevant Public Functions**

`public void Boost(float boostValue, float maxVelocityIncrease)` - Increases the players speed and max velocity by the given ammounts instantly

`public void setMaxVelocity(float maxVelocity)` - Directly sets the players max velocity

`public void setSpeed(float newSpeed)` - Directly sets the players speed


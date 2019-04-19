**Script(s) Referenced:** [`ScoreBoi.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/ScoreBoi.cs)

The scoring system in _Reboot_ is calculated through a combination of time spent in the max speed channel, collectibles found, and a multiplier based on the player's highest speed channel reached. 

```C#
        //Speed Multiplier
        if (ch == SpeedChannel.SPEEDY)
            speedMultiplier = 1;
        else if (ch == SpeedChannel.FAST)
            speedMultiplier = 2;
        else if (ch == SpeedChannel.BLUR)
            speedMultiplier = 3;
        else if (ch == SpeedChannel.LIGHTNING)
            speedMultiplier = 4;
        else if (ch == SpeedChannel.WOW_SO_FAST)
            speedMultiplier = 5;
        else if (ch == SpeedChannel.LIVE_IN_DARKNESS)
            speedMultiplier = 6;
```

The time-based aspect of the score utilizes an editor-exposed base score variable called `baseScore`. This variable is the highest possible score the player can achieve if they get complete their play session below a set time limit. These time limits vary based on speed channel and are set in the `bestTimesPerSpeed` array. The array values can be set in the Unity editor. 

The player's score begins to drop off once the timer has reached a point greater than the `bestTimesPerSpeed` variable for the player's highest speed channel. The score decreases by subtracting `timePenalty` from the base score. 

Collectibles increase the player's score by multiplying the `scoreBonus` variable by the number of collectibles gathered during the play session. 
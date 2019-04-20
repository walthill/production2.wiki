### **Rails**

Rails work by carrying the transform of the player through a lerp or slerp for curved rails from point A to point B.  These points are public transforms contained by the script that must be created and set up before the rail can be used.  A boolean for curved and straight rails control the angle of the path the player is lerped.

### **Multiple Point Rails**
Multiple points can be added to a rail to create multi-point rails.  The rail detects if the player has traveled a chosen percentage of distance between two points before moving the player to the next point on the rail.
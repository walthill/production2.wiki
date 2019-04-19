**Script(s) Referenced:** [`PlayerSkateMovement.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSkateMovement.cs)

## Crouching

Crouching is a movement mechanic that is currently handled outside of the player movement script. 

Crouching is mapped to the B button and when the button is pressed, the player object's rigidbody is applied a downward force in the direction of the global down. The force value here is currently hard coded to a value of 100. 

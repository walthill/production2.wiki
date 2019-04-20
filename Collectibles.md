### **Collectibles**

Collectibles are spinning, floating objects that are essentially a trigger collision box and a floppy disk model.  Each collectible has a type which should be set before running the game.

### **Collectible Container**

The collectible tracker is a script on the player that keeps track of how many collectibles the player has picked up and is able to return the number of each type of collectible the player has picked up.  These numbers are stored in a standard C# dictionary where the key is an enum of collectible types and the value stored is an int.
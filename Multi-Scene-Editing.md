For a quick overview of Unity's multi scene editing, read up on the Unity Manual entry [here](https://docs.unity3d.com/Manual/MultiSceneEditing.html)

_Reboot_ makes extensive use of Unity's multi-scene editing. For example, the player and camera exist within their own dedicated scene, while the level layout is represented within its own scene. This decision means that we can minimize merge conflicts within scene files. 

It also means that our game builds must make use of [multi-scene loading]() 

In editor, this means that to edit and test the game, you must drag multiple scenes into the hierarchy. For example, to test player movement in the editor, you must load the Player, UI, and Level1_City scenes. 
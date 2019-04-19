For a quick overview of Unity's multi scene editing, read up on the Unity Manual entry [here](https://docs.unity3d.com/Manual/MultiSceneEditing.html)

_Reboot_ makes extensive use of Unity's multi-scene editing. For example, the player and camera exist within their own dedicated scene, while the level layout is represented within its own scene. This decision means that we can minimize merge conflicts within scene files. 

It also means that our game builds must make use of [multi-scene loading](https://github.com/walthill/production2/wiki/Loading-Level-Scenes) 

In editor, this means that to test gameplay elements, you must drag multiple scenes into the hierarchy. For example, to test player movement in the editor, you must load the Player, UI, and Level1_City scenes. This will ensure that playing the game in editor is most similar to the full game experience and ensures that no exceptions are thrown from [scene relays](https://github.com/walthill/production2/wiki/Scene-Relay).

**NOTE:** When testing gameplay, a quick way to open all the necessary scenes in the hierarchy is to run the editor's player mode from within the LoadingScene scene. 
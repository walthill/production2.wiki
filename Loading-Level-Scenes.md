**Script(s) Referenced:** [`LoadingScreen.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/LoadingScreen.cs), [`SceneLoadingBoi.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/SceneLoadingBoi.cs)

# Loading Level Scenes

Due to our use of Unity's [multi-scene editing](https://github.com/walthill/production2/wiki/Multi-Scene-Editing), we needed to implement a way to load those scenes in when building the executable for _Reboot_. To solve this problem, we built an editor-friendly script to dynamically load in all the required scenes, with a loading screen displayed during the loading process. `SceneLoadingBoi` also contains functions for unloading levels.

## Setting up the Scene Boi
**NOTE:** Make sure any scenes you want to load are placed added to the [Build Settings](https://docs.unity3d.com/Manual/BuildSettings.html).

The level loading process is all handled in the LoadingScene scene. The SceneController object contains the `SceneLoadingBoi` script. The script loads all levels based on their **build order** in the Unity build settings. `loadingSceneIndex` stores the build index of the LoadingScene scene. 

For any scenes that should exist across loading screens and menus, add the build order of those scenes to the `mPersistentScenes` list. 

For the scenes that are needed only to play an individual level, the SceneLoadingBoi makes use of `mLevelScenes` which is a list of `ListWrapper` structs. An individual`ListWrapper` struct represents all the levels and level loading data needed to load and light a single gameplay level. `ListWrapper` structs contain an integer list representing the needed scene build numbers. These structs also contain the build index value of the scene that should be set as active in order to use the proper lighting data for the game level. 

```C#
//mLevelScenes is a list of ListWrappers

public class ListWrapper
{
    public int lightingScene;
    public List<int> sceneList;
}
```

## Performing a load
Loading in the necessary scenes is handled in the `Start()` function of `SceneLoadingBoi`. The persistent scenes are loaded in first and the level scenes are loaded afterwards. There is a private variable `currentLevelIndex` which specifies which element from `mLevelScenes` to load. 

Loading is performed asynchronously. For each level scene loaded, a function call is made to the loading screen in order to correspond the loading bar with the progress of the asynchronous loading. 

```C#
foreach (int sceneNum in mLevelScenes[index].sceneList)
{
    loadingScreen.Show(SceneManager.LoadSceneAsync(sceneNum, LoadSceneMode.Additive));
}
```

Once an asynchronous loading call has been made for each scene, `SceneLoadingBoi` waits for player input. While waiting for player input, the active scene is set. Once player input is received, the loading screen is deactivated, Time.timeScale is set to 1, and the game clock begins to run. 


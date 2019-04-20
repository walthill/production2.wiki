**Script(s) Referenced:** [`UISceneRelay.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/UISceneRelay.cs), [`PlayerSceneRelay.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/PlayerSceneRelay.cs), [`LoadingSceneRelay.cs`](https://github.com/walthill/production2/blob/develop/prototype3/P3/Assets/Scripts/LoadingSceneRelay.cs)

# Scene Relay

Scene Relays are scene-based singletons that act as centralized hubs for passing data between scenes. These classes solve the problem of passing information between scenes in cases where a class needs information from another scene that it cannot access through easier or more efficient means. 

For example, the `UISceneRelay` script contains a `[SerializeField]` variable that references the UI canvas within the UI scene. And because `UISceneRelay` is a singleton, this allows for entities such as the player character to send data to or alter the state of the canvas.

```C#
    [SerializeField] GameObject canvas;

    [...]

    public void HideUI()
    {
        canvas.SetActive(false);
    }
    public void ShowUI()
    {
        canvas.SetActive(true);
    }

```
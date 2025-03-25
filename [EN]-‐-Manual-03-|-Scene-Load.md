## ARM Scene Loading System Usage Guide

- Asynchronously load/activate/unload Addressable scenes through `ARM.Scenes`
- Returns [ARMOperationHandle](https://github.com/HuiSungz/Unity-AddressableResourcesSystem/wiki/%5BEN%5D-%E2%80%90-Features-%7C-Container-Handle) for progress tracking, completion callbacks, and synchronous detection (polling).

### 01. Supported Features

| Feature | Method | Description |
|:--|:--|:--|
| Scene Load (Key) | LoadScene(string key, LoadSceneMode, activateOnLoad) | Asynchronously loads a scene using a key value |
| Scene Load (AssetReference) | LoadScene(AssetReference reference, LoadSceneMode, activateOnLoad) | Asynchronously loads a scene using AssetReference |
| Scene Unload (Key) | UnloadScene(string key) | Asynchronously unloads a scene by key |
| Scene Unload (AssetReference) | UnloadScene(AssetReference reference) | Unloads a scene loaded via AssetReference |
| Scene Unload (SceneEntry) | UnloadScene(SceneEntry entry) | Unloads a scene by directly specifying SceneEntry |
| Scene Activation | ActivateScene(SceneEntry entry) | Activates an already loaded scene |
| Get Loaded Scene Info (Key) | TryGetLoadedEntry(string key, out SceneEntry) | Retrieves loaded scene information by key |
| Get Loaded Scene Info (Reference) | TryGetLoadedEntry(AssetReference, out SceneEntry) | Retrieves loaded scene information by AssetReference |
| Unload All Scenes | UnloadAllScenes() | Unloads all scenes currently loaded through the controller |

### 02. Usage Examples

#### 01. Scene Load via Key

```csharp
private async void LoadSceneByKey()
{
    var loadHandle = ARM.Scenes.LoadScene("GamePlayScene", LoadSceneMode.Single, activateOnLoad: false);

    loadHandle.OnProgressChanged += progress =>
    {
        Debug.Log($"Scene Load Progress: {progress * 100f}%");
    };

    var sceneEntry = await loadHandle.AsUniTask();

    if (sceneEntry != null)
    {
        Debug.Log("Scene loaded! Activating...");
        var activateHandle = ARM.Scenes.ActivateScene(sceneEntry);
        await activateHandle.AsUniTask();
        Debug.Log("Scene activated!");
    }
}
```

#### 02. Scene Load via AssetReference

```csharp
[SerializeField] private AssetReference mySceneReference;

private async void LoadSceneByReference()
{
    var loadHandle = ARM.Scenes.LoadScene(mySceneReference, LoadSceneMode.Additive);

    var sceneEntry = await loadHandle.AsUniTask();
    if (sceneEntry != null)
    {
        Debug.Log("Scene loaded!");
    }
}
```

#### 03. Unload Scene

```csharp
private async void UnloadSceneByKey()
{
    var unloadHandle = ARM.Scenes.UnloadScene("GamePlayScene");
    await unloadHandle.AsUniTask();

    if (!unloadHandle.HasError)
    {
        Debug.Log("Scene unloaded!");
    }
}
```

#### 04. Unload All Scenes

```csharp
private async void UnloadAllScenes()
{
    bool result = await ARM.Scenes.UnloadAllScenes();
    Debug.Log(result ? "All scenes unloaded." : "Scene unload failed.");
}
```

### 03. Diagrams

✅ Operation Flow Diagram

```mermaid
sequenceDiagram
    participant UserScript
    participant ISceneController
    participant SceneController
    participant Addressables
    participant Registry

    UserScript->>ISceneController: LoadScene(key)
    ISceneController->>SceneController: LoadSceneAsync
    SceneController->>Addressables: LoadResourceLocationsAsync
    Addressables-->>SceneController: Return locations
    SceneController->>Addressables: LoadSceneAsync
    Addressables-->>SceneController: Return SceneInstance
    SceneController->>Registry: Register scene
    SceneController->>UserScript: Return SceneEntry
```
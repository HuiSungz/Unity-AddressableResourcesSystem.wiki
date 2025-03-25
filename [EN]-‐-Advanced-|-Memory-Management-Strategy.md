## Asset Entry Operation Method

- `AssetEntry` is a core container class that wraps Addressables resources.
  - `Get<T>()`: Retrieves resource of specified type and increases `ReferenceCount`
  - `Release`: Decreases `ReferenceCount`, internally calls `ARM.ReleaseAsset()` when count reaches 0
  - `Instantiate`: Creates prefab instance for GameObject types and ensures automatic Release on destruction through `MonoBehaviourTracker`

- GameObject Instantiate Flow
  - Call `AssetEntry.Instantiate()`
  - Internally calls `Get<GameObject>()`, references Prefab and increases ReferenceCount
  - Calls `Object.Instantiate()` and adds `MonoBehaviourTracker` component to created instance
  - Registers `assetEntry.Release()` to `MonoBehaviourTracker.OnDestroyedCallback` -> Automatic `Release` on instance destruction

- This approach gives GameObjects a natural mirroring management pattern
- Users get automatic reference management when instances are deleted without additional management code

## Management Strategy for General Assets like Sprite, AudioClip

- ReferenceCount increases when calling `Get<T>()`
```
VERY IMPORTANT!
When retrieving directly through Get<T>, Release() must be called after use.
It's recommended to "mirror release" this Release call timing with MonoBehaviour's OnDestroy()
or Disposable.Dispose() timing.
```

✅ Mirroring Strategy Example

```csharp 
private AssetEntry _spriteEntry;
private Image _image;

public void LoadSprite(AssetEntry entry)
{
    _spriteEntry = entry;
    _image.sprite = entry.Get<Sprite>();
}

private void OnDestroy()
{
    _image.sprite = null;
    _spriteEntry?.Release();
}
```

- Memory leaks occur if `Release()` method is missed
- `Reference Count` can be tracked through `ARM Reference Tracker` during play mode

## Batch Load Considerations

- Assets with `BatchLoaded` flag true operate to prevent forced release regardless of ReferenceCount
- These resources are used for batch preloading and long-term caching

> However, careful management required in following situations:<br>
> Scene transitions: Memory leaks if unnecessary batch resources remain.<br>
> Large context switches: Long-remaining large SpriteAtlas, AudioClip etc. can cause memory explosion.

✅ Recommended Strategy

- Create and manage Batch Utility classes per game context
- Batch Load needed on context entry → Batch release through ARM.ReleaseBatch() on context exit

```csharp
public static class GameContextAssetManager
{
    private static List<string> _batchKeys = new();

    public static async UniTask PreloadContextAssets()
    {
        await ARM.LoadBatch("UIAtlas_Batch");
        _batchKeys.Add("UIAtlas_Batch");

        await ARM.LoadBatch("ContextAudio_Batch");
        _batchKeys.Add("ContextAudio_Batch");
    }

    public static void ReleaseContextAssets()
    {
        foreach (var key in _batchKeys)
        {
            ARM.ReleaseBatch(key);
        }
        _batchKeys.Clear();
    }
}
```

## Summary

| Item | Description |
|:--|:--|
| Get<T>() Usage | Increases ReferenceCount, Release required |
| Instantiate() | Automatic Release management for GameObject via tracker |
| Release() Call | Must call in OnDestroy/Dispose for mirror release |
| BatchLoaded Caution | Cannot force release, recommend batch management via utility during context switch, beware of memory leaks |
| Debug Tools | Real-time reference count and handle state tracking possible via ARM Reference Tracker |

## AssetEntry Extension and Instantiate Flow

```mermaid
flowchart TD
    UserCode -- Call --> GetAsset["AssetEntry.Get<T>()"]
    GetAsset -- Success --> AssetLoaded("Asset Load and ReferenceCount++")
    AssetLoaded -- Return --> AssetReference("Instance or Resource in Use")
    
    AssetReference -- On Destroy --> DestroyCallback["OnDestroyed or Dispose Call"]
    DestroyCallback -- Call --> ReleaseAsset("AssetEntry.Release()")
    ReleaseAsset -- Operation --> RefCountDown("ReferenceCount-- and Auto Release if 0")
```

### Batch Load Strategy

```mermaid
flowchart TD
    BatchLoadStart("BatchLoad Start") --> BatchRegister("Register BatchLoaded in Registry")
    BatchRegister --> InUse("Asset in Use (Independent of RefCount)")
    InUse --> SceneTransition("Scene Transition or Context Exit")
    SceneTransition --> ReleaseAllBatches("Call ReleaseAllBatches()")
    ReleaseAllBatches --> ForceRelease("Force Release All BatchLoaded Items")
    ForceRelease --> IssueOccurs("Objects Still Referenced Risk Null or Memory Leak")
    IssueOccurs --> Caution("Therefore Recommend Utility Class or Context Management")
```
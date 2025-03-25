## ARM Asset Loading System Usage Guide

- Addressable assets can be loaded and released in Batch or Individual mode through `ARM.Assets`
- Operations are processed asynchronously, and loading progress and completion can be monitored through [ARMOperationHandle](https://github.com/HuiSungz/Unity-AddressableResourcesSystem/wiki/%5BEN%5D-%E2%80%90-Features-%7C-Container-Handle)

### 01. Supported Features

| Feature | Method | Description |
|:--|:--|:--|
| Batch Load | BatchLoad(List<AssetLabelReference> labels) | Asynchronously loads multiple assets grouped by labels at once |
| Individual Load (Key) | Load(string key) | Asynchronously loads a single asset via key value |
| Individual Load (AssetReference) | Load(AssetReference reference) | Asynchronously loads a single asset via AssetReference |
| Check Loaded Asset (Key) | TryGetLoadedEntry(string key, out entry) | Synchronously checks if an asset is already loaded and registered |
| Check Loaded Asset (Reference) | TryGetLoadedEntry(AssetReference, out entry) | Synchronously checks if an asset is loaded via AssetReference |
| Release Batch Load | ReleaseBatches(List<AssetLabelReference> labels) | Releases assets batch-loaded by specific labels |
| Release All Batch Loads | ReleaseAllBatches() | Releases all currently batch-loaded assets at once |

### 02. Usage Examples (Asynchronous)

#### 01. Batch Loading via Labels

```csharp
// Fields
[SerializeField] private List<AssetLabelReference> _labels;

// Run Methods
private async void LoadBatchAssets()
{
    var batchHandle = ARM.Assets.BatchLoad(_labels);
    await batchHandle.AsUniTask(); // Wait for async completion
    
    if (batchHandle.Result)
    {
        Debug.Log("Batch load complete!");
    }
    else
    {
        Debug.LogError("Batch load failed!");
    }
}
```

#### 02. Single Load via Key

```csharp
private async void LoadSingleAssetByKey()
{
    var loadHandle = ARM.Assets.Load("MyCharacterPrefab");
    var assetEntry = await loadHandle.AsUniTask();
    
    assetEntry.Instantiate();
    Debug.Log("Loaded asset and instantiated!");
}
```

#### 03. Single Load via AssetReference

```csharp
[SerializeField] private AssetReferenceGameObject myAssetReference;

private async void LoadSingleAssetByReference()
{
    var loadHandle = ARM.Assets.Load(myAssetReference);
    var assetEntry = await loadHandle.Task;

    assetEntry.Instantiate();
    Debug.Log("Loaded asset from reference!");
}
```

#### 04. Check for Already Loaded Asset

```csharp
private void CheckIfAssetIsAlreadyLoaded()
{
    if (ARM.Assets.TryGetLoadedEntry("MyCharacterPrefab", out var entry))
    {
        Debug.Log("Asset is already loaded and cached.");
    }
    else
    {
        Debug.Log("Asset not found in loaded entries.");
    }
}
```

#### 05. Release Batch Loaded Assets

```sharp
[SerializeField] private List<AssetLabelReference> _labels;

private void ReleaseBatchAssets()
{
    ARM.Assets.ReleaseBatches(_labels);
    Debug.Log("Released batch-loaded assets.");
}
```

#### 06. Release All Batch Loaded Assets

```csharp
private void ReleaseAllBatchAssets()
{
    ARM.Assets.ReleaseAllBatches();
    Debug.Log("Released all batch-loaded assets.");
}
```

### 03. Usage Examples (Synchronous)

```sharp
private void LoadWithHandleCallback()
{
    var handle = ARM.Assets.Load("MyCharacterPrefab");

    handle.OnCompleted += completedHandle =>
    {
        if (completedHandle.HasError)
        {
            Debug.LogError("Load failed: " + completedHandle.OperationException);
            return;
        }

        Debug.Log("Load completed with callback!");
        completedHandle.Result.Instantiate();
    };

    // Optional progress tracking
    handle.OnProgressChanged += progress =>
    {
        Debug.Log($"Progress updated: {progress * 100f}%");
    };
}
```

### 04. Summary

| Category | Method | Return Type |
|:--|:--|:--|
| Batch Load | ARM.Assets.BatchLoad() | ARMOperationHandle(bool) |
| Individual Load (Key) | ARM.Assets.Load(key) | ARMOperationHandle(AssetEntry) |
| Individual Load (Reference) | ARM.Assets.Load(reference) | ARMOperationHandle(AssetEntry) |
| Release | ReleaseBatches() / ReleaseAllBatches() | void |

### 05. Diagrams

✅ 1️⃣ ARM.Assets (AssetController) Overall Flow

```mermaid
graph TD
    UserScript -->|BatchLoad / Load Call| IAssetController
    IAssetController -->|Batch| AssetBatchLoader
    IAssetController -->|Individual| AssetIndividualLoader
    AssetBatchLoader --> ARMOperationHandle
    AssetIndividualLoader --> ARMOperationHandle
    ARMOperationHandle -->|Complete/Fail| UserScript
```

✅ 2️⃣ Batch Load

```mermaid
sequenceDiagram
    participant User
    participant IAssetController
    participant AssetBatchLoader
    participant ARMOperationHandle
    participant Registry

    User->>IAssetController: BatchLoad(labels)
    IAssetController->>AssetBatchLoader: LoadAsync(labels)
    AssetBatchLoader->>Registry: Check label locations
    AssetBatchLoader->>ARMOperationHandle: Update progress
    AssetBatchLoader->>Registry: Register loaded keys
    AssetBatchLoader->>ARMOperationHandle: Complete(success)
```

✅ 3️⃣ Individual Load(Key/Reference)

```mermaid
sequenceDiagram
    participant User
    participant IAssetController
    participant AssetIndividualLoader
    participant Registry
    participant ARMOperationHandle

    User->>IAssetController: Load(key/reference)
    IAssetController->>AssetIndividualLoader: LoadAsync(key)
    AssetIndividualLoader->>Registry: Check if already loaded
    alt Already loaded
        AssetIndividualLoader->>ARMOperationHandle: Complete(existing entry)
    else Load new
        AssetIndividualLoader->>Addressables: Load asset
        AssetIndividualLoader->>Registry: Register loaded asset
        AssetIndividualLoader->>ARMOperationHandle: Complete(new entry)
    end
```
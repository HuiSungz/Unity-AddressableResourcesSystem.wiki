## ARMOperationHandle

- A custom asynchronous handle that contains progress status, results, completion callbacks, and error information for asynchronous operations.
- Similar to Addressables' `AsyncOperationHandle` but allows for custom Progress, Callback & Convert UniTask functionality.

### 01. ARMOperationHandle<T>

| Field / Property | Description |
|:--|:--|
| IsDone | Operation completion status (true/false) |
| HasError | Error occurrence during operation (true/false) |
| OperationException | Exception object from operation (null if none) |
| Result | Result value upon completion (T) |
| Progress | Progress rate (0 ~ 1.0f) |
| OnCompleted | Event called upon completion |
| OnProgressChanged | Event called when progress changes |
| AsUniTask() | Convertible to UniTask<T> (supports await) |

✅ Usage Example

```csharp
var handle = ARM.Assets.Load("MyPrefabKey");
handle.OnProgressChanged += progress => 
{
    Debug.Log($"Loading Progress: {progress * 100f}%");
};
handle.OnCompleted += h => 
{
    if (h.HasError)
        Debug.LogError(h.OperationException);
    else
        Debug.Log("Load Completed!");
};
// Wait with UniTask
var result = await handle.AsUniTask();
```

### 02. Asset Entry

- A container object holding information about loaded assets.
- Provides handle caching, reference count management, and release functionality for multiple locations.

| Field / Property | Description |
|:--|:--|
| Key | Asset identification key |
| ReferenceCount | Current number of references |
| HandleMap | Map of loaded resource locations and handles |
| IsBatchLoaded | Whether batch loaded |
| Get<T>() | Returns already loaded resource and increases reference count |
| Release() | Decreases reference count and auto-releases if needed |

✅ Usage Example

```csharp
var handle = ARM.Assets.Load("MyPrefabKey");
var entry = await handle.AsUniTask();
var prefab = entry.Get<GameObject>();
var instance = Object.Instantiate(prefab);
// Or support direct Instantiate from Entry
var go = entry.Instantiate();
go.transform.position = Vector3.zero;
// Auto Release on destruction (tracker attached)
```

### 03. Scene Entry

- A container that tracks information and status of scenes loaded via Addressables.

| Field / Property | Description |
|:--|:--|
| Key | Scene identification key |
| SceneMode | LoadSceneMode (Single or Additive) |
| SceneHandle | Scene loading handle |
| SceneInstance | Returns SceneInstance object |
| Scene | Directly returns Unity's Scene object |
| IsValid | Whether scene is valid (Handle success and validity) |
| Activate() | Returns ARM method to activate delayed activation scenes |

✅ Usage Example

```csharp
var loadSceneHandle = ARM.Scenes.LoadScene("BattleScene", LoadSceneMode.Additive, false);
var sceneEntry = await loadSceneHandle.AsUniTask();
// Scene loaded but not activated
var activateHandle = sceneEntry.Activate();
await activateHandle.AsUniTask();
// Scene is now fully activated
Debug.Log($"Scene {sceneEntry.Scene.name} is now active.");
```

### 04. Diagrams

#### 01. ARMOperationHandle

```mermaid
sequenceDiagram
    participant User
    participant ARMOperationHandle
    participant AsyncProcess
    
    User->>ARMOperationHandle: Create and Return
    AsyncProcess->>ARMOperationHandle: Update Progress
    AsyncProcess->>ARMOperationHandle: Complete(result) or Fail(exception)
    ARMOperationHandle->>User: Call OnCompleted callback
    User->>ARMOperationHandle: AsUniTask() awaitable
```

#### 02. Asset Entry Structure

```mermaid
classDiagram
    class AssetEntry {
        +string Key
        +bool IsBatchLoaded
        +ushort ReferenceCount
        +Dictionary~IResourceLocation, AsyncOperationHandle~ HandleMap
        +T Get~T~()
        +void Release()
        +GameObject Instantiate()
    }
```

#### 03. Scene Entry Structure

```mermaid
classDiagram
    class SceneEntry {
        +string Key
        +LoadSceneMode SceneMode
        +AsyncOperationHandle~SceneInstance~ SceneHandle
        +Scene Scene
        +bool IsValid
        +ARMOperationHandle~bool~ Activate()
    }
```
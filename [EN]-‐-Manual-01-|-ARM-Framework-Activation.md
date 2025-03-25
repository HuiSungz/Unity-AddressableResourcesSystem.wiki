## ARM Framework Activation

- The ARM framework must be activated to use batch loading, individual loading, and other asset management functions.
- There are two methods of activation:
  1. Synchronous activation: ARM.Activate()
  2. Asynchronous activation: ARM.ActivateAsync()

### 01. Activation Overview

- The ARM framework operates as a singleton and provides a static interface for asset and scene management.
- Upon completion or failure of activation, callback events notify the current state.

> Static Interface Structure

| Property/Method | Description |
|:-------:|:-------:|
| Assets | Asset controller access |
| Scenes | Scene controller access |
| Initialized | Whether ARM is initialized |
| Activate() | Synchronous initialization |
| ActivateAsync() | Asynchronous initialization |

### 02. Callback

- ARM provides callbacks for success and failure events during initialization

```csharp
public static class Callbacks
{
    public static event Action OnActivateCompleted;
    public static event Action OnActivateFailed;

    internal static void RaiseOnActivateCompleted()
    {
        OnActivateCompleted?.Invoke();
    }

    internal static void RaiseOnActivateFailed()
    {
        OnActivateFailed?.Invoke();
    }
}
```

- This approach allows components and objects to execute or load after initialization, even in synchronous mode.

### 03. Usage Examples

1️⃣ Sync Activation Example:

```csharp
private void Start()
{
    ARM.Callbacks.OnActivateCompleted += () =>
    {
        Debug.Log("Activate Completed");
    };
    ARM.Activate();
}
```

2️⃣ Async Activation Example:

```csharp
private async void Start()
{
    await ARM.ActivateAsync();
    // Custom Callback
    OnARMInitializComplete?.Invoke();
}
```

### 04. Summary

| Item | Description |
|:-------:|:-------:|
| Activation Necessity | Required step before using ARM features such as asset loading and scene loading |
| Synchronous Method | ARM.Activate() |
| Asynchronous Method | ARM.ActivateAsync() |
| Success Callback | ARM.Callbacks.OnActivateCompleted |
| Failure Callback | ARM.Callbacks.OnActivateFailed |

### 05. Activation Flow Diagram

```mermaid
sequenceDiagram
    participant UserScript
    participant ARM
    participant Addressables
    participant Registry
    participant Callbacks

    UserScript->>ARM: Activate() or ActivateAsync()
    ARM->>Registry: Clear all entries
    ARM->>HandleTrackingSystem: Release all handles
    ARM->>Addressables: InitializeAsync()
    Addressables-->>ARM: Initialization Result
    alt Success
        ARM->>Registry: Add Keys
        ARM->>Callbacks: RaiseOnActivateCompleted()
    else Failure
        ARM->>Callbacks: RaiseOnActivateFailed()
    end
    Callbacks-->>UserScript: OnActivateCompleted / OnActivateFailed
```

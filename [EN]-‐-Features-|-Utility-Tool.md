## ARM Debugging

- The ARM Debug Settings window is a Unity editor tool that allows easy toggling of the framework's debug mode.
- This feature automatically adds/removes the `ARM_DEBUGGING` symbol to/from your project.
- During debugging, more detailed information can be output through the `Verbose` logger.


### 01. Features

| Feature Item | Description |
|:--|:--|
| Target Platform | Manage symbols for platforms like Standalone / iOS / Android / WebGL / Windows Store |
| Enable ARM Debugging Toggle | Switch functionality to add/remove ARM_DEBUGGING symbol |
| Current Define Symbols | Shows Define Symbol list for currently selected platform. Green indicator if ARM_DEBUGGING exists |
| Refresh Button | Force reload symbols and status |
| Enable/Disable Debugging Button | Toggle debugging mode based on current state |

### 02. Verbose Logger

- The Verbose class handles internal logging functionality of the ARM system.
- No overhead when removed in builds as logging methods don't execute without the symbol.

### 03. Usage

- Unity Top Menu > ARM > Debug Settings

![Image](https://github.com/user-attachments/assets/db4259a9-7a74-4cc6-940d-9ec12a076093)

- Enable/Disable debugging mode
- Direct symbol verification and modification
- Symbol selection available for specific platforms

## ARM Reference Tracker

### 01. Overview

- A powerful debugging/optimization tool for real-time tracking and monitoring during game execution (PlayMode).
- Easily check the following items in loaded entries:
  1. Asset Key (Primary Key)
  2. Reference Count
  3. Batch Load Status (Batch Loaded / Individual Loaded)
  4. Current Handle Count (Handle Map Count)
  5. Track actual GameObject usage and Scene reference locations

### 02. Launch and Open

✅ Menu Path

> Unity Menu -> ARM -> Reference Tracker

> <b>Note</b><br>
> Only works in Play Mode.<br>
> Shows notification in editor state

<img width="1510" alt="Image" src="https://github.com/user-attachments/assets/7d7e7fea-3ed6-45a3-ba14-475284afb7d4" />

### 03. Key Features

- Asset List
  - Key: Primary Key
  - Ref Count: Current reference count
  - Batch Loaded: Shows batch loading status (Yes/No)
  - Handle Count: Number of loaded resource handles


- Color Distinction
  - Orange: Batch Loaded
  - Green: Individual Loaded
  - Blue Highlight: Currently selected item

- Search Function
  - Filters assets containing entered Key in search box

- Sorting Options

| Sort Criteria | Description |
|:--|:--|
| Key | Sort by key name |
| Ref Count (High to Low) | Sort by reference count descending |
| Ref Count (Low to High) | Sort by reference count ascending |
| Batch Loaded First | Prioritize batch loaded assets |
| Individual Loaded First | Prioritize individually loaded assets |
| Handle Count | Sort by handle count descending |

- Detail View
  - Detailed information about selected asset
  - Key
  - Batch Loaded
  - Reference Count
  - Handle Map Count & List
  - Handles
    - Location Key
    - Status (Success, Fail)
    - Resource Type
    - Percentage
  - Reference Usage Tracking
    - GameObject paths in currently loaded Scene
    - Reference count & handle count information

### 04. Auto Refresh

- Automatically refreshes status every second by default
- Adjustable refresh rate via `Refresh Rate` Slider (0.1s ~ 5.0s)


### 05. Settings Storage

- All settings (sort method, display filters, refresh rate, etc.) are saved in `EditorPrefs`
- Persists across Unity editor restarts

### 06. Internal Diagrams

```mermaid
graph TD
  subgraph Editor
    ARMTrackerWindow
    ARMTrackerReflectionData
    AssetEntryProxy
    ARMTrackerSettings
  end
  ARMTrackerWindow -->|Query and Refresh| ARMTrackerReflectionData
  ARMTrackerReflectionData -->|Create Data| AssetEntryProxy
  ARMTrackerWindow -->|Load/Save Settings| ARMTrackerSettings
  AssetEntryProxy -->|Reflect| AddressableManage::AssetEntry
  ARMTrackerReflectionData -->|Find ARM Singleton| AddressableManage::ARM
  AddressableManage::ARM -->|Registry Access| AssetRegistry
  AssetRegistry -->|Assets Dictionary| AssetEntry
```

### 07. Summary

| Feature Item | Description |
|:--|:--|
| Real-time Monitoring | Track currently loaded Addressable assets and reference states in real-time |
| Auto Refresh Rate Setting | Adjustable update interval (0.1-5 seconds), continuous updates during Play |
| Detailed Reference Tracking | Track handles and GameObject reference paths for each asset (display Scene paths) |
| Advanced Filtering and Sorting | Various sorting options and Batch/Individual view filters provided |
| Essential Tool for Asset Memory Debugging | Recommended for memory leak and abnormal reference management |
## ARMOperationHandle

- 비동기 작업의 진행 상태, 결과, 완료 콜백, 에러 정보를 담는 커스텀 비동기 핸들입니다.
- Addressables의 `AsyncOperationHandle`과 비슷하지만 사용자 정의 Progress, Callback & Convert UniTask가 가능합니다.

### 01. ARMOperationHandle<T>

필드 / 속성 | 설명
-- | --
IsDone | 작업 완료 여부 (true/false)
HasError | 작업 중 오류 발생 여부 (true/false)
OperationException | 작업 중 발생한 예외 객체 (없으면 null)
Result | 완료 시 결과 값 (T)
Progress | 진행률 (0 ~ 1.0f)
OnCompleted | 완료 시 호출되는 이벤트
OnProgressChanged | 진행률 변경 시 호출되는 이벤트
AsUniTask() | UniTask<T>로 변환 가능 (await 지원)

✅ 사용 예시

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

// UniTask로 대기
var result = await handle.AsUniTask();
```

### 02. Asset Entry

- 로딩 완료된 에셋에 대한 정보를 담고 있는 컨테이너 객체입니다.
- 여러 로케이션의 핸들 캣깅, 참조 카운트 관리 및 해제 기능을 제공합니다.

필드 / 속성 | 설명
-- | --
Key | 해당 에셋의 식별 키
ReferenceCount | 현재 참조 중인 횟수
HandleMap | 로드된 리소스 로케이션 및 핸들 맵
IsBatchLoaded | 배치 로드 여부
Get<T>() | 이미 로드된 리소스 반환 및 참조 카운트 증가
Release() | 참조 카운트 감소 및 필요 시 자동 해제

✅ 사용 예시

```csharp
var handle = ARM.Assets.Load("MyPrefabKey");
var entry = await handle.AsUniTask();

var prefab = entry.Get<GameObject>();
var instance = Object.Instantiate(prefab);

// 또는 Entry에서 직접 Instantiate 지원
var go = entry.Instantiate();
go.transform.position = Vector3.zero;

// 파괴 시 자동 Release(트래커가 달려 있음)
```

### 03. Scene Entry

- Addressables로 로드된 씬의 정보와 상태를 추적하는 컨테이너입니다.

필드 / 속성 | 설명
-- | --
Key | 씬 식별 키
SceneMode | LoadSceneMode (Single 또는 Additive)
SceneHandle | 씬 로딩 핸들
SceneInstance | SceneInstance 객체 반환
Scene | Unity의 Scene 객체 직접 반환
IsValid | 현재 씬이 유효한지 (Handle 성공 및 유효 여부)
Activate() | 지연 활성화 되어있는 씬을 활성화하는 ARM 메서드 반환

✅ 사용 예시

```csharp
var loadSceneHandle = ARM.Scenes.LoadScene("BattleScene", LoadSceneMode.Additive, false);
var sceneEntry = await loadSceneHandle.AsUniTask();

// 씬이 로드되었지만 활성화 안 된 상태일 때
var activateHandle = sceneEntry.Activate();
await activateHandle.AsUniTask();

// 이제 해당 씬이 활성화 완료됨
Debug.Log($"Scene {sceneEntry.Scene.name} is now active.");
```

### 04. 다이어그램

#### 01. ARMOperationHandle

```mermaid 
sequenceDiagram
    participant User
    participant ARMOperationHandle
    participant AsyncProcess
    
    User->>ARMOperationHandle: 생성 및 반환
    AsyncProcess->>ARMOperationHandle: Progress 업데이트
    AsyncProcess->>ARMOperationHandle: Complete(result) 또는 Fail(exception)
    ARMOperationHandle->>User: OnCompleted 콜백 호출
    User->>ARMOperationHandle: AsUniTask() await 가능
```

#### 02. Asset Entry 구성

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

#### 03. Scene Entry 구성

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
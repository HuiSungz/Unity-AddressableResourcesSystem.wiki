## Asset Entry 동작 방식

- `AssetEntry`는 Addressables 리소스를 래핑하는 핵심 컨테이너 클래스입니다.
  - `Get<T>()`: 지정 타입의 리소스를 가져오며 `ReferenceCount`를 증가시킵니다.
  - `Release`: `ReferenceCount`를 감소시키며, 카운트가 0이되면 내부적으로 `ARM.ReleaseAsset()` 호출
  - `Instantiate`: 게임오브젝트 타입일 때 프리팹 인스턴스를 생성하고, `MonoBehaviourTracker`를 통해 파괴시 자동 Release를 보장합니다.

- GameObject Instantiate Flow
  - `AssetEntry.Instantiate()` 호출
  - 내부적으로 `Get<GameObject>()` 호출, Prefab 참조 및 ReferenceCount 증가
  - `Object.Instantiate()` 호출 후 생성된 인스턴스에 `MonoBehaviourTracker` 컴포넌트 추가
  - `MonoBehaviourTracker.OnDestroyedCallback`에 `assetEntry.Release()` 등록 -> 인스턴시 파괴 시 자동 `Release`

- 이 방식 덕분에 GameObject는 자연스러운 미러링(Mirroring) 관리 패턴을 갖게 됩니다.
- 사용자는 별도의 관리 코드 없이도 인스턴스 삭제 시 자동으로 레퍼런스 관리가됩니다.

## Sprite, AudioClip 등 일반 에셋 관리 전략

- `Get<T>()`호출 시 해당 리소스의 레퍼런스 카운트가 증가합니다.
```
매우 중요!
직접 Get<T>를 통해 가져온 경우, 사용 후 반드시 Release()를 호출해야합니다.
이 Release 호출 시점은 일반적으로 MonoBehaviour의 OnDestroy()
또는 Disposable.Dispose() 시점에 맞추어 "미러링 해제"를 추천합니다.
```

✅ 미러링 전략 예시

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

- `Release()`메서드를 누락할 시 메모리 누수가 발생합니다.
- `Reference Count`는 플레이모드 중 `ARM Reference Tracker`를 통해 추적이 가능합니다.

## Batch Load 주의사항

- `BatchLoaded` 플래그가 true인 에셋은 ReferenceCount에 관계없이 강제로 릴리즈 불가능하도록 동작합니다.
- 해당 리소스는 일괄 사전 로드(Preload) 및 장기 캐싱 용도로 사용합니다.

> 하지만 다음 상황에서 반드시 관리 주의:<br>
> 씬 이동 시 : 필요 없는 배치 리소스가 남으면 메모리 누수.<br>
> 대형 컨텍스트 전환 시 : 오래 남아있는 대형 SpriteAtlas, AudioClip 등이 메모리 폭증의 원인이 됨.

✅ 권장되는 전략

- 게임 컨텍스트 별 Batch Utility 클래스를 만들어 관리.
- 컨텍스트 진입 시 필요한 Batch Load → 컨텍스트 종료 시 ARM.ReleaseBatch() 호출로 일괄 릴리즈.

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

## 요약, 정리

항목 | 설명
-- | --
Get<T>() 사용 | ReferenceCount 증가, 반드시 Release 필요
Instantiate() | GameObject는 트래커로 자동 Release 관리
Release() 호출 | OnDestroy/Dispose에서 반드시 호출하여 미러링 해제
BatchLoaded 주의 | 강제 릴리즈 불가, 컨텍스트 전환 시 유틸리티로 일괄 관리 권장, 메모리 누수 주의
디버깅 도구 | ARM Reference Tracker 통해 실시간 레퍼런스 카운트 및 핸들 상태 추적 가능

## AssetEntry Extension and Instantiate Flow

```mermaid
flowchart TD
    UserCode -- 호출 --> GetAsset["AssetEntry.Get<T>()"]
    GetAsset -- 성공 --> AssetLoaded("에셋 로드 및 ReferenceCount++")
    AssetLoaded -- 반환 --> AssetReference("사용 중인 인스턴스 or 리소스")
    
    AssetReference -- 파괴시 --> DestroyCallback["OnDestroyed or Dispose 호출"]
    DestroyCallback -- 호출 --> ReleaseAsset("AssetEntry.Release()")
    ReleaseAsset -- 동작 --> RefCountDown("ReferenceCount-- 및 0이 되면 자동 릴리즈")
```

## Batch Load Strategy

```mermaid
flowchart TD
    BatchLoadStart("BatchLoad 시작") --> BatchRegister("레지스트리에 BatchLoaded 등록")
    BatchRegister --> 사용중("에셋 사용 중 (RefCount와 무관)")
    사용중 --> 씬이동("씬 이동 또는 컨텍스트 종료")
    씬이동 --> ReleaseAllBatches("ReleaseAllBatches() 호출")
    ReleaseAllBatches --> 강제해제("모든 BatchLoaded 항목 강제 해제")
    강제해제 --> 문제발생("아직 참조 중인 객체는 Null 또는 Memory Leak 위험")
    문제발생 --> 주의("따라서 유틸리티 클래스 또는 컨텍스트 관리 권장")
```
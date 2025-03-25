## ARM Debugging

- ARM Debug Settings 윈도우는 프레임워크의 디버그 모드를 손쉽게 켜고 끌 수 있는 유니티 에디터 도구입니다.
- 이 기능을 통해 `ARM_DEBUGGING` 심볼을 프로젝트의 자동으로 추가/삭제 합니다.
- 디버깅 시 `Verbose` 로거를 통해 보다 상세한 정보를 출력할 수 있습니다.

### 01. 기능

기능 항목 | 설명
-- | --
Target Platform | Standalone / iOS / Android / WebGL / Windows Store 등 플랫폼별 심볼 관리 가능
Enable ARM Debugging 토글 버튼 | ARM_DEBUGGING 심볼을 추가 / 제거하는 스위치 기능
Current Define Symbols | 현재 선택된 플랫폼의 Define Symbol 목록을 보여줌. ARM_DEBUGGING이 있으면 녹색 표시
Refresh 버튼 | 심볼 및 상태를 강제로 다시 불러옴
Enable / Disable Debugging 버튼 | 현재 상태에 맞게 디버깅 모드를 토글

### 02. Verbose Logger

- Verbose 클래스는 ARM 시스템 내부 로깅 기능을 담당합니다.
- 심볼이 없으면 로깅 메서드가 실행되지 않기 때문에 빌드 시 제거할 경우 오버헤드가 없습니다.

### 03. 사용 방법

- 유니티 상단 메뉴 > ARM > Debug Settings

![Image](https://github.com/user-attachments/assets/db4259a9-7a74-4cc6-940d-9ec12a076093)

- 디버깅 모드 활성화/비활성화
- 심볼 직접 확인 및 변경 가능
- 특정 플랫폼에서만 심볼 선택 가능

## ARM Reference Tracker

### 01. 개요

- 게임 실행 중(PlayMode)중에 실시간으로 추적 및 모니터링할 수 있는 강력한 디버깅/최적화 도구입니다.
- 로드 된 항목에서는 다음 항목들을 쉽게 확인할 수 있습니다.
  1. 에셋 키 (Primary Key)
  2. 참조 카운트 (Reference Count)
  3. 배치 로드 여부 (Batch Loaded / Individual Loaded)
  4. 현재 핸들 개수 (Handle Map Count)
  5. 실제 사용중인 GameObject 및 Scene 내 참조 위치 추적

### 02. 실행 및 열기

✅ 메뉴 경로
> Unity Menu -> ARM -> Reference Tracker

> <b>주의</b><br>
> 플레이 모드에서만 동작합니다.<br>
> 에디터 상태에서는 알림창이 표기

<img width="1510" alt="Image" src="https://github.com/user-attachments/assets/7d7e7fea-3ed6-45a3-ba14-475284afb7d4" />

### 03. 주요 기능 설명

- 에셋 목록
  - Key : Primary Key
  - Ref Count : 현재 참조 횟수
  - Batch Loaded : 배치 로딩 여부 표시 (Yes/No)
  - Handle Count : 로드된 리소스 핸들 개수

- 색상으로 구분
  - 주황색: Batch Loaded
  - 녹색: Individual Loaded
  - 파란색 하이라이트: 현재 선택된 항목

- 검색 기능
  - 검색창에 입력하면 해당 `Key`가 포함된 에셋만 필터링해서 표기됩니다.

- 정렬 옵션

정렬 기준 | 설명
-- | --
Key | 키 이름순 정렬
Ref Count (High to Low) | 참조 카운트 높은 순
Ref Count (Low to High) | 참조 카운트 낮은 순
Batch Loaded First | 배치 로드 에셋을 우선 표시
Individual Loaded First | 개별 로드 에셋을 우선 표시
Handle Count | 핸들 개수 기준 내림차순 정렬

- 상세 패널 (Detail View)
  - 선택한 에셋의 정보를 세부적으로 확인할 수 있습니다.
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
    - 현재 로드된 Scene 내 GameObject 경로
    - 참조 카운트 & 핸들 개수 정보 표기

### 04. 자동 새로고침

- 기본적으로 1초마다 자동으로 상태를 새로고침합니다.
- `Refresh Rate` Slider를 조정해 갱신 주기 변경 가능 (0.1s ~ 5.0s)

### 05. 설정 저장

- 모든 설정 값 (정렬 방식, 표시 필터, 새로고침 주기 등)은 `EditorPrefs`에 저장이 됩니다.
- 이는 유니티 에디터가 재시작 되어도 상태를 유지합니다.

### 06. 내부 다이어그램

```mermaid
graph TD
  subgraph Editor
    ARMTrackerWindow
    ARMTrackerReflectionData
    AssetEntryProxy
    ARMTrackerSettings
  end

  ARMTrackerWindow -->|조회 및 갱신| ARMTrackerReflectionData
  ARMTrackerReflectionData -->|데이터 생성| AssetEntryProxy
  ARMTrackerWindow -->|설정 로드/저장| ARMTrackerSettings
  AssetEntryProxy -->|Reflect| AddressableManage::AssetEntry
  ARMTrackerReflectionData -->|ARM Singleton 찾기| AddressableManage::ARM
  AddressableManage::ARM -->|Registry 접근| AssetRegistry
  AssetRegistry -->|Assets 딕셔너리| AssetEntry
```

### 07. 요약

기능 항목 | 설명
-- | --
실시간 모니터링 | 현재 로드된 Addressable 에셋 및 참조 상태를 실시간으로 트래킹 가능
자동 새로고침 주기 설정 | 갱신 주기 조절 가능(0.1~5초), Play 중 지속적 업데이트
상세 참조 추적 기능 | 각 에셋의 핸들 및 GameObject 참조 경로를 추적 (Scene 내 경로 표시)
고급 필터링 및 정렬 지원 | Batch / Individual 보기 필터, 정렬 옵션 다양하게 제공
에셋 메모리 상태 디버깅에 필수 도구 | 메모리 릭 및 비정상 참조 관리 시 필수로 사용 추천


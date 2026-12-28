# [스테이지 기획서] PCG 던전 시퀀스 · 층 구조 · 최종 방 · 기믹

> **문서 버전**: v2.0 (PCG 던전 기반 전면 개정)
> **이전 버전**: `[Deprecated]스테이지_시스템_구버전.md` (고정 맵 + 웨이브 사이클 + StageInfo 분기 방식)
>
> **구버전 대비 핵심 변경점**
> | 항목 | 구버전 | 현행 (v2.0) |
> | :--- | :--- | :--- |
> | 맵 | `StageInfo`의 고정 레벨(`MapName`) 스트리밍 | 시드 기반 **실내 PCG 던전**을 층마다 절차 생성 |
> | 진행 단위 | 스테이지 로드맵(`StagePools` 후보 분기) | **정해진 층수(`Floor`)를 순서대로 등반** |
> | 전투 루프 | 순차 웨이브 3사이클 → 인지 과부하 노드 LV1~3 | **방 단위 인카운터** + **최종 방 목표물**(여과기 마운트 / 기믹 노드) |
> | 클리어 판정 | GameMode가 웨이브 카운트로 판정 | **최종 방 목표물 액터가 직접 판정**하고 포탈을 개방 |
> | 보스 | `BOSS_` 스테이지 / 듀얼 포탈 / 보스 릴레이 | 정화 층마다 보스 등장, **마지막 층은 미정화 감정 수만큼 보스 동시 등장** |

---

## 1. 용어 정의

| 용어 | 정의 |
| :--- | :--- |
| **시퀀스 (Sequence)** | 마을에서 출발해 마을로 돌아오기까지의 1회 런. `SequenceInfo` 데이터 테이블의 1행. |
| **층 (Floor)** | 시퀀스를 구성하는 PCG 던전 1장. `FloorIndex`는 0부터 시작하며 `TotalFloors - 1`이 마지막 층. |
| **런 시드 (RunSeed)** | 시퀀스 전체에서 공유되는 시드. 층 레이아웃 시드·방 스폰 시드는 `RunSeed + FloorIndex`에서 결정론적으로 파생된다. |
| **타겟 감정 (Target Emotions)** | 해당 시퀀스에서 정화해야 하는 감정 목록 (8대 감정 중 1~N개). |
| **정화 층** | 최종 방에 여과기 마운트 스팟이 나오고, 여과 완료 시 **타겟 감정 1개(마지막 층은 남은 전부)가 정화**되는 층. |
| **최종 방 (Final Room)** | 층의 마지막 방. 최종 방 목표물(여과기 마운트 / 기믹 노드), 보스, 다음 층 포탈이 배치된다. |

---

## 2. 시퀀스 런 라이프사이클

```mermaid
flowchart TD
    A["마을: 스테이지 진입 기믹 상호작용"] --> B["진입 함수 호출 (시퀀스 키 전달)"]
    B --> C["무기·스탯·보유 에이전트 0번 슬롯 저장"]
    C --> D["풀스크린 전환 UI로 화면 가림"]
    D --> E["PCG 레벨 스트리밍 + 서버/클라 동일 시드로 층 생성"]
    E --> F["전원 스폰 준비 완료 → 시작 방 텔레포트 → UI 해제"]
    F --> G["카운트다운 5초 → 전투 시작"]
    G --> H["방 탐색 · 인카운터 · 보상 상자"]
    H --> I["최종 방 목표 달성 → 다음 층 포탈 개방"]
    I --> J{"마지막 층인가?"}
    J -- 아니오 --> K["호스트가 포탈 진입 → 기존 층 전부 제거"]
    K --> D
    J -- 예 --> L["정산 UI (획득 아이템 선택)"]
    L --> M["무기 해제 · 기존 층 제거 → 마을 귀환"]
```

### 2.1 진입
* 마을의 스테이지 진입점에서 **단일 진입 함수**를 호출한다. (현재 구현명: `AP1GameMode::Debug_CreatePCGLevel(RunSeed, FloorIndex, Theme, SequenceKey)` — 추후 정식 명칭으로 변경 예정)
* `SequenceKey`가 주어지면 `/Game/Data/Info/SequenceInfo`에서 해당 행을 로드하고 정화 상태(정화된 감정, 보스 풀 인덱스 등)를 초기화한다.
* `RunSeed <= 0`이면 서버가 무작위 시드를 생성한다.

### 2.2 층 이동
* 다음 층으로 이동할 때는 **같은 시퀀스 상태(정화된 감정, 보스 순번)를 유지**한 채 `FloorIndex`만 +1 하여 재생성한다. (`AP1GameMode::AdvanceToNextPCGFloor()`)
* 층 이동 시에도 **진입과 동일한 풀스크린 전환 UI**가 출력되어 플레이어가 맵 생성 과정을 보지 않는다.
* 이전 층의 지오메트리와 스폰 액터는 **전부 제거**된 뒤 새 층이 생성된다.

### 2.3 귀환
* 마지막 층의 포탈에 진입하면 정산 단계(`StartStageClosingSequence`)로 넘어간다.
  1. 전원 무기 해제 → 정산 UI 출력 (획득 아이템 선택)
  2. 전원 선택 완료 → `ReturnToTown()`: 현재 PCG 층 전체 정리(`AP1GameState::ClearCurrentPCGFloor`), 마을 레벨 로드, 동료 디스폰
  3. 마을 도착 시 0번 슬롯 기반 무기/애니메이션 레이어/스탯 복원

---

## 3. 시퀀스 데이터 (`SequenceInfo`)

* **경로**: `/Game/Data/Info/SequenceInfo.SequenceInfo` (DataTable, Row 구조체 `FSequenceInfoRow`)

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `SequenceDisplayName` | `FString` | UI 표시용 시퀀스 이름 |
| `TargetEmotions` | `TArray<EEmotionType>` | 정화 대상 감정 목록 |
| `Floor` | `int32` | **PCG 시퀀스 총 층수** |
| `MaxStageIndex` | `int32` | *(레거시)* 구버전 스테이지 수. `Floor`가 0일 때만 대체값으로 사용 |
| `StagePools` | `TArray<FStagePoolGroup>` | *(레거시)* 구버전 스테이지 분기 후보. PCG에서는 사용하지 않음 |

**총 층수 결정 우선순위**: `Floor (> 0)` → `MaxStageIndex (> 0)` → `UP1DungeonPCGDataAsset::DefaultTotalFloors` (기본 5)

```json
{
  "Name": "SEQ_CHAPTER_01",
  "SequenceDisplayName": "제1 인지 방역 구역 심층 조사",
  "TargetEmotions": ["Joy", "Anticipation", "Sadness"],
  "Floor": 5
}
```

---

## 4. 층 유형 배정 규칙

층이 생성될 때 서버가 `DeterminePCGFinalRoomPlan()`으로 **최종 방 목표물의 종류와 보스 구성**을 결정한다.

### 4.1 배정 알고리즘
1. **남은 미정화 감정** = `TargetEmotions` 중 아직 정화되지 않은 감정 목록 (`R`개)
2. **마지막 층** (`FloorIndex == TotalFloors - 1`)
   * 기믹 노드 **금지**. 무조건 **여과기 마운트 층(정화)**.
   * 마운트 스팟 수 `M = max(1, R)`, 보스 수도 `M`.
3. **중간 층** — 마지막 층 몫으로 **미정화 감정을 최소 1개 항상 유보**한다.
   * 중간 층에서 정화 가능한 수 = `R - 1`
   * `R - 1 > 0`이고, (`FloorIndex`가 **홀수**이거나 **남은 중간 층 수 ≤ R - 1**)이면 → **여과기 마운트 층(정화)**, 마운트 스팟 1개, 중간 보스 1기
4. **일반 층** — 위 조건에 해당하지 않으면 시드 기반 50:50으로
   * **기믹 노드 층** 또는 **여과기 마운트 층(비정화)** 중 하나

### 4.2 층 유형 요약

| 층 유형 | 최종 방 목표물 | 대량 적 유입 시점 | 포탈 개방 조건 | 보스 |
| :--- | :--- | :--- | :--- | :--- |
| **정화 층 (중간)** | 여과기 마운트 스팟 ×1 | 여과기 설치 직후 | 여과 완료(수확) → 보스 등장 → **보스 처치** | 중간 보스 1기 (`MidBossMonsterPool`) |
| **정화 층 (마지막)** | 여과기 마운트 스팟 ×M | **스팟마다** 여과기 설치 직후 (M회) | M개 여과기 전부 수확 → 보스 M기 **동시 등장** → **전원 처치** | 메인 보스 M기 (`BossMonsterPool`) |
| **비정화 여과기 층** | 여과기 마운트 스팟 ×1 | 여과기 설치 직후 | **대량 적 전멸** | 없음 |
| **기믹 노드 층** | 인지 과부하 노드 | 노드 주변 트리거 반경 진입 직후 | **대량 적 전멸** 또는 **노드 파괴** (파괴 시 남은 적 정리) | 없음 |

### 4.3 예시 (`Floor = 5`, 타겟 감정 3개)

| 층 | FloorIndex | 남은 미정화 (R) | 판정 | 결과 |
| :--- | :--- | :--- | :--- | :--- |
| 1층 | 0 | 3 | 짝수, 남은 중간 층 4 > 2 | 일반 층 (기믹 노드 / 비정화 여과기) |
| 2층 | 1 | 3 | **홀수** | 정화 층 → 1개 정화 |
| 3층 | 2 | 2 | 짝수, 남은 중간 층 2 > 1 | 일반 층 |
| 4층 | 3 | 2 | **홀수** | 정화 층 → 1개 정화 |
| 5층 | 4 | 1 | **마지막 층** | 마운트 스팟 1개 + 메인 보스 1기 |

> 중간 정화 층에서 여과를 실패해도(포탈만 열고 지나가는 경로는 없음) 마지막 층에서 **남은 미정화 감정 수만큼** 마운트 스팟과 보스가 등장하므로, 시퀀스는 항상 클리어 가능한 구조를 유지한다.

---

## 5. 층 생성 (레이아웃)

### 5.1 그리드 및 공간 규격 (`FDungeonDimensionsConfig`)

| 항목 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `CellSizeCm` | 800 | 그리드 1칸 크기 |
| `WallHeightCm` | 800 | 벽 1단 높이 (벽 에셋 800×800 통일) |
| `WallStackCount` | 2 | 방 벽·기둥 수직 적층 단수 (방 천장고 1,600cm) |
| `bCorridorSingleHeight` | true | 복도는 1단(800cm) 유지 → **압축(복도)→개방(방)** 공간 대비 |
| `bEnableCeiling` | true | 방·복도 천장 타일 생성 |
| `bCeilingCastShadow` | false | 천장이 라이트를 가리지 않아 실내가 어두워지지 않음 |
| `bCeilingIgnoreCamera` | false | 카메라가 천장 밖으로 나가지 않도록 Block 유지 |
| `WallThicknessCm` | 80 | 벽 두께 |

### 5.2 방 구성
* **시작 방 (Start Room)**: 안전 구역. 적 없음. 4인 플레이어 스폰 지점(`StageSpawn` 태그 PlayerStart) 배치.
* **중간 방 (Mid Room)**: 메인 경로 상 **2~7개** (레이아웃 시드로 결정).
* **보상 경로 방 (Reward Route)**: 메인 경로에서 분기되는 곁가지 방 **0~2개**. 전투 없이 보상 상자 확정 배치.
* **최종 방 (Final Room)**: 메인 경로의 끝. 최종 방 목표물·보스·포탈 배치.
* 방과 방은 **L자 복도**로 연결되며, 방 메쉬의 소켓(출입구)을 기준으로 연결 쌍을 선정한다.

### 5.3 생성 안정성
* 레이아웃 생성 실패 시 **재시도(최대 5회, 시드 해시 변형)** → 중간 방 수를 줄인 **축소 폴백** → 최종적으로 **기본 폴백 레이아웃**을 사용한다.
* 생성 후 시작 방에서 최종 방까지 **모든 방의 연결성을 검증**한다.

### 5.4 지오메트리 조립 규칙
* **벽**: 2D 다중 그리드 벽 풀(`W×H`, 예: 2×2, 1×3)을 우선 배치하고, 맞는 크기가 없으면 작은 블록으로 채운다. 바로 옆 칸에 동일한 특수 벽이 연속되지 않도록 방지.
* **기둥/코너**: 안쪽 코너(Inner)와 바깥 코너(Outer)를 구분 배치. 다중 그리드 벽 내부에는 기둥을 배치하지 않는다(전광판 등 관통 방지).
* **아치**: 복도-방 연결부는 아치 프레임(1단 높이)으로 처리.
* **천장**: 방/복도 천장 메쉬 풀 + 다중 셀 천장 풀 지원.
* **테마**: `EStageTheme` (Default / DarkBuilding / LightBuilding / Steampunk / Clockwork / Industrial)별 `UDungeonThemeMeshDataAsset`로 메쉬 세트를 교체한다.

### 5.5 환경 프롭 (공허함 완화)
테마 데이터 에셋의 프롭 풀에서 방마다 배치한다. 좌표 1개당 오브젝트 1개만 허용(중복 방지).

| 프롭 풀 | 배치 기준 |
| :--- | :--- |
| `WallProps` | 벽면 기준 바닥 포인트 (벽을 등지고 배치) |
| `CornerProps` | 방 모서리 대각선 안쪽 |
| `CeilingProps` / `CorridorCeilingProps` | 방/복도 천장면 |
| `InteriorPillarProps` | 방 내부 기둥 |
| `CenterFloorProps` | 방 중앙 바닥 (러그 등, Z-파이팅 방지 +2cm) |

* 각 프롭은 회전 오프셋, 랜덤 Yaw 지터, **스케일/높이 랜덤 범위**를 개별 설정할 수 있다.

---

## 6. 방 인카운터 (일반 방)

### 6.1 방 진입 트리거와 바리케이드
* 각 방의 출입구마다 **진입 트리거**가 있으며(폭 = 출입구 폭의 약 0.65배 반폭 → 옆 사잇길 누락 방지), 플레이어가 처음 진입하는 순간 인카운터가 **1회** 시작된다.
* 진입 즉시 모든 출입구에 **일방향 바리케이드**가 생성된다.
  * 외부 → 내부 진입은 허용, 내부 → 외부 탈출은 차단 (뒤늦게 온 동료도 합류 가능).
  * 바리케이드는 NavMesh 동적 장애물(`NavArea_Null`)로 등록되어 적 AI도 방 밖으로 경로를 잡지 않는다.
* **해제 조건**: 방에 등록된 전투 대상(적 에이전트 + 설정 시 차단 허수아비)이 **전부 처치**되면 바리케이드가 사라진다.
* 보상 경로 방은 인카운터/바리케이드가 없다.

### 6.2 방 아키타입
일반 중간 방은 방 스폰 시드로 아래 4종 중 하나가 균등 확률로 결정된다.

| 아키타입 | 컨셉 | 스폰 구성 | 주 스폰 구역 |
| :--- | :--- | :--- | :--- |
| **CombatCluster** | 정면 난전 | `SwarmEnemyPool`에서 `ThreatBudget/2` 기 (3~7) | 중앙 (`CenterPoints`) |
| **SmallSkirmish** | 소규모 교전 | `SkirmishEnemyPool`에서 `ThreatBudget/2` 기 (2~4) | 벽 320cm 구역 |
| **StatueGuard** | 석상 수호 | `StatueEnemyPool` 1~2기 (예산 10 이상 시 2기) + 호위 `SkirmishEnemyPool` 1~3기 | 중앙 + 벽 320cm |
| **ScarecrowGate** | 출구 봉쇄 | **모든 출구 앞에 차단 허수아비** + 확률적 중앙 석상(`ScarecrowGateCenterStatueChance`, 기본 50%) + 확률적 적(`ScarecrowGateEnemyChance`, 기본 50%, 1~4기) | 출구 앞 / 중앙 / 벽 320cm |

* `bRequireBlockingScarecrowsClearedForBarricade = true`(기본)이면 ScarecrowGate 방은 **차단 허수아비까지 모두 파괴해야** 바리케이드가 해제된다. (의도된 기획: 허수아비가 출구를 막는 방)

### 6.3 위협 예산 (ThreatBudget)
방 크기와 층 진행도에 따라 적 수량이 증가한다.

* **기본 예산**: 일반 11 / 소형 방(정규화 셀 ≤ 2) 7 / 대형 방(≥ 7) 15 / SmallSkirmish·RewardRoute 5

$$
\text{FloorScale} = 1 + 0.04 \times \text{FloorIndex} + 0.35 \times \frac{\text{FloorIndex}}{\max(1, \text{TotalFloors} - 1)}
$$

$$
\text{ThreatBudget} = \max(1, \operatorname{round}(\text{BaseBudget} \times \text{FloorScale}))
$$

### 6.4 방 좌표 구역 (스폰 기준점)
| 구역 | 벽면으로부터 거리 | 용도 |
| :--- | :--- | :--- |
| `Wall120cmPoints` | 약 60~220cm | 석상, 보상 상자, 최종 방 외곽 사방 유입 지점 |
| `Wall320cmPoints` | 약 220~420cm | 소규모 교전, 전술 배치 |
| `CenterPoints` | 420cm 초과 | 군집 적, 플레이어 4인 스폰, 중앙 기믹 |

### 6.5 출입구 기믹 · 보상 상자
* **출입구 기믹**: 출입구마다 `DoorwayGimmickSpawnChance`(기본 75%) 확률로 `DoorwayGimmickPool`에서 가중치 선택. 입구용/출구용 구분(`bForEntrance`), 문지방에서 방 안쪽 거리(`DistanceFromDoorCm`) 지정.
* **보상 상자**:
  * 보상 경로 방: **확정** 스폰
  * 일반 방: `NormalRoomChestChance`(기본 20%). 직전 방에 상자가 있었으면 확률 × `ConsecutiveChestDecay`(기본 0.5)
  * 스폰 위치: 벽 120cm 지점 중 **출입구에서 가장 먼 곳**
  * 상자 종류: `RewardChestPool`에서 **가중치 랜덤** (예: 1단계 7.0 / 2단계 2.5 / 3단계 0.5)

---

## 7. 최종 방 상태 머신

> **책임 분리 원칙**: 최종 방의 트리거 발동, 대량 적 유입, 클리어 판정, 포탈 개방은 **최종 방 목표물 액터(`AP1FinalObjectiveBase`)가 직접 책임**진다. GameMode/GameState는 **포탈 진입 요청을 받아 다음 층 생성과 플레이어 이동만** 담당한다.

### 7.1 공통 규격 (`AP1FinalObjectiveBase`)
| 함수 | 역할 |
| :--- | :--- |
| `SetupFinalRoomWithDataAsset(...)` | 최종 방 중심에 목표물 배치, 포탈 참조 연결(초기 숨김·충돌 비활성), 보스 스폰 계획 설정 |
| `TriggerSwarmAmbush` / `TriggerSwarmAmbushWave` | 최종 방 외곽(`Wall120cmPoints`, 없으면 반경 800cm 원형)에서 `FinalSwarmBaseCount`(기본 8)기 유입. 풀: `FinalSwarmEnemyPool` → 비어 있으면 `SwarmEnemyPool` |
| `EvaluateFloorClearCondition()` | 층 유형별 클리어 조건 판정 |
| `OpenNextFloorPortal()` | 포탈 가시성·충돌 활성화 (1회 보장) |
| `CleanupRemainingSwarm()` | 남은 대량 적 정리 |

### 7.2 여과기 마운트 층 흐름 (`AP1PCGFilterMountObjective`)

```mermaid
stateDiagram-v2
    [*] --> 대기: 마운트 스팟 M개 배치
    대기 --> 유입: 스팟에 여과기 설치
    유입 --> 유입: 다른 스팟에 추가 설치 (스팟마다 1웨이브)
    유입 --> 비정화판정: 비정화 층
    비정화판정 --> 포탈개방: 대량 적 전멸
    유입 --> 여과중: 정화 층
    여과중 --> 보스등장: M개 여과기 전부 수확 완료
    보스등장 --> 포탈개방: 보스 전원 처치
    포탈개방 --> [*]
```

* 여과기는 `AFilterMountSpot`(또는 그 자식 클래스)에만 설치할 수 있다.
* **정화 확정 시점**은 마운트 즉시가 아니라 **여과기 수확 완료 시점**(`AP1EmotionFilter::ExecuteHarvest` → `OnFilterHarvestedEvent`)이다.
* 수확 완료 시 GameMode에 정화된 감정을 통지(`NotifyPCGEmotionPurified`)하여 이후 층 배정에 반영된다.
* 마지막 층의 다중 마운트 스팟은 `MultiMountSpotSpacingCm`(기본 300cm) 간격으로 배치된다.

### 7.3 기믹 노드 층 흐름 (`AP1PCGGimmickNodeObjective`)
* 최종 방 중앙에 인지 과부하 노드(`AP1GimmickNodeBase`)를 스폰한다.
* 플레이어가 노드 주변 트리거 반경(`AmbushTriggerRadiusCm`, 기본 1,200cm)에 진입하면 대량 적 유입.
* **대량 적 전멸** 또는 **노드 파괴** 중 먼저 달성한 쪽으로 포탈 개방. 노드 파괴로 열린 경우 남은 적은 정리된다.

### 7.4 보스 등장 규칙
| 상황 | 보스 풀 | 선택 방식 |
| :--- | :--- | :--- |
| 중간 정화 층 | `MidBossMonsterPool` (비어 있으면 `BossMonsterPool`) | 시퀀스 공용 순번(`NextBossPoolIndex`)으로 0, 1, 2… 순차, 배열 끝에 도달하면 0으로 순환 |
| 마지막 층 (M = 1) | `BossMonsterPool` | 순차 순번 |
| 마지막 층 (M ≥ 2) | `BossMonsterPool` | **M기를 랜덤으로 골라 동시 등장** |
| 풀이 모두 비어 있음 | `EmotionBossMap[TargetEmotion]` → `DefaultBossClass` | 폴백. 그래도 없으면 보스 처치로 간주(소프트락 방지) |

* 보스 위치: 최종 방 중심에서 입구 반대 방향으로 `BossOffsetFromCenterCm`(기본 800cm).
* **마지막 층 진행 흐름**: 여과기 설치 → 몰려오는 적 처치 → 여과 완료 → 보스 동시 등장 → 전원 처치 → 포탈 개방

---

## 8. 포탈 및 층 전환

### 8.1 다음 층 포탈 (`AP1StagePortal`)
* 최종 방 중심에서 `PortalOffsetFromCenterCm`(기본 1,200cm) 위치에 스폰되며, 클리어 전까지 숨김 상태.
* `ConfigureForPCGNextFloor(CurrentFloorIndex, TotalFloors)`로 PCG 포탈 모드가 되고, **다음 층 번호(또는 마을 귀환)를 표시**하는 텍스트가 전체 클라이언트에 복제된다.
* **리슨 서버 호스트 플레이어가 접촉해야** 작동한다. 마지막 층이면 정산 → 마을 귀환, 아니면 `AdvanceToNextPCGFloor()`.

### 8.2 전환 단계 (`EFloorTransitionStep`)
`TransitionUIStart` → `TransitionObscured`(전원 화면 가림 완료) → `LevelLoading` → `NavMeshBuilding` → `WaitingAllPlayersSpawnReady`(전원 로컬 지오메트리 생성 완료) → `TransitionFinishing`(텔레포트·장비 복원·UI 해제) → `ActiveCombat`

* 전환 시작 즉시 전원 이동을 잠가 추락을 방지한다.
* 시작 방 스폰 지점(`StageSpawn` 태그)으로 텔레포트한 뒤 0번 슬롯 기반 무기/애님 레이어/스탯/보유 에이전트를 복원한다.

---

## 9. 스테이지 기믹

### 9.1 인지 과부하 노드 (`AP1GimmickNodeBase`)
* **오브젝트 성격**: 공격·이동하지 않는 정적 기믹. GAS 기반 전용 AttributeSet 보유.
* **보유 스탯**: `MaxHealth`, `PhysicsDefense`, `EmoDefense`, `DamageCap` (`GimmickNodeInfo` 데이터 테이블의 `Name` 행에서 초기화)
* **데미지 캡 및 방어 연산**:
  * 단일 타격 피해 ≤ `DamageCap` → **피해 무효(0)**
  * 단일 타격 피해 > `DamageCap` → 초과분에만 방어율 적용

$$
\text{유효 피해량} = (\text{단발 타격 데미지} - \text{DamageCap}) \times (1 - \text{방어율})
$$

* **EP 보상**:
  * 감정 공격으로 유효 피해 시: 주변 플레이어에게 해당 감정 **EP 400** 즉시 지급 (`bGrantEPOnDamage`)
  * 파괴 시: **누적 피해가 가장 큰 감정**의 **EP 2,000**을 주변 플레이어에게 지급

### 9.2 허수아비 (`AP1ScarecrowBase`, 인지 과부하 노드 상속)
* 노드와 동일하게 **공격하지 않고** 체력·방어력·데미지 캡만 보유한다.
* ScarecrowGate 방의 **출구 차단** 용도 및 방 내부 추가 배치(`ExtraScarecrowClass`) 용도로 사용.
* **파괴 보상**: **8대 감정 전부**에 `AllEmotionsEPReward`(기본 100)씩 EP 지급. 종류별 수치는 블루프린트 자식 클래스에서 결정 (예: A형 100, B형 1,000).
  * 지급 범위: 반경 `EPRewardSearchRadius`(기본 1,500cm) 내 플레이어, 또는 `bRewardAllPlayersOnDestruction = true` 시 전원
* 데이터 테이블 없이 BP에서 직접 스탯을 지정하는 옵션(`bOverrideStatsWithoutDataTable`) 제공.

### 9.3 감정 여과기 (`AP1EmotionFilter`)
* **컨셉**: 에이전트들의 감정 폭주로 오염된 MageNet 심층 구역을 정화하기 위해 플레이어가 지참하는 장치. 스탯 '감정친화도'로 획득 EP 증폭 가능.
* **설치**: 최종 방의 여과기 마운트 스팟(`AFilterMountSpot` 및 자식 클래스)에서 상호작용으로 설치. 스팟당 1개.
* **여과 수치 축적**: 층 전역에서 적에게 가한 데미지가 실시간으로 축적된다. (플레이어 수 N으로 나눈 값이 전달됨)
* **완충 자동 수확**: 데이터 에셋의 `TargetRequiredDamage`에 도달하면 자동 수확 → 전역 모든 플레이어에게 `RewardEmotions` EP 지급 후 소멸.
* **피격 리스크**: 없음 (적 공격으로 수치가 차감되거나 파괴되지 않음).
* **감정 여과기 종류 (4종, `UP1EmotionFilterDataAsset`)**:
  1. **일반 여과기**: 주입 감정 = 정화 감정 (배수 1.0)
  2. **변환 여과기**: 주입 감정 ≠ 정화 감정, 점수 배수 0.5 (스킬 빌드 유지 대가)
  3. **타락한 여과기**: 주입 감정 ≠ 정화 감정, 점수 배수 1.0, 대신 다음 층 적 스펙 강화 (하이리스크)
  4. **혼합 감정 여과기**: 연관 감정 2종 동시 보유. 완충 시 2개 타겟 감정 동시 정화, 필요 데미지 4,000, 속성별 배수 0.75
* **과여과 강제 정화**: 비타겟 감정 여과로 누적 4,000 데미지마다 남은 미정화 타겟 감정 1개를 강제 정화한다.
* **잔존 규칙**: 다음 층으로 이관되지 않으며, 층 종료 시 초기화.

### 9.4 보상 상자 (`AP1RewardChestBase`)
* 1·2·3단계 상자가 있으며, 모두 **몸체 + 뚜껑 분리 구조**. 뚜껑 원점은 한쪽 변 중앙(힌지).
* **열림 연출**: 상호작용 시 천천히 열리기 시작 → 빠르게 가속 → **145° + 5° 오버슈트**로 덜컥 멈춤 (최대 150°, 그 이상은 메쉬 클리핑).
  * 힌지 축(Roll 등)과 목표 회전은 에디터에서 설정.
  * `LidOpenCurve`(`UCurveFloat`)를 지정하면 커브로 세밀 조정, 미지정 시 기본 이징 적용.
* **보상**: 상자 클래스 변수의 드롭 키(예: `ChestJoy_1`)로 드롭 테이블을 조회해 **스테이지 인벤토리(전원 공유)**에 지급.
* **VFX**: 상자 내부 아이템 발광 VFX(보상 획득 후 자동 소멸) + 열림 순간 버스트 VFX. 위치는 에디터에서 조정 가능.

---

## 10. 인벤토리 · 드롭 · 정산

* **인벤토리 이원화**: 마을 인벤토리와 스테이지 인벤토리가 완전히 분리 운영된다. **스테이지 인벤토리는 모든 플레이어가 공유**한다.
* **적 드롭**: 적 에이전트 사망 시 드롭 테이블에서 `{AgentName}_{StageRarity}` 행을 조회해 드롭 아이템을 생성한다.
* **아이템 반출 규칙**: 시퀀스 종료 시 획득 아이템 중 **최대 10개**를 선택해 마을 인벤토리로 가져간다.
* **재화 획득**: "작은 동전 주머니", "큰 동전 주머니" 등의 아이템을 반출하거나, 판매용 아이템(예: 사이버 금괴)을 마을 상인에게 판매한다.
* **EP 및 성장 규칙**:
  * 마을 귀환 시 누적된 모든 **EP(감정 점수)는 0으로 초기화**.
  * 캐릭터 레벨/경험치 개념 없음 (에이전트 합성을 통한 스탯 증가와 스킬 빌드로 성장).

---

## 11. 멀티플레이 동기화 원칙

| 대상 | 생성 주체 | 동기화 방식 |
| :--- | :--- | :--- |
| 레이아웃·벽·바닥·천장·프롭 (ISM) | **서버와 각 클라이언트가 로컬로 생성** | `RunSeed` + `FloorIndex`를 전달받아 **결정론적으로 동일한 결과**를 생성 |
| 적, 기믹, 상자, 포탈, 바리케이드, 목표물 | **서버 단독 스폰** | 액터 리플리케이션 |
| 층 상태 (`FDungeonFloorSyncState`) | 서버 | 시드, 층 번호, 총 층수, 테마, 정화 여부, 타겟 감정, 전환 단계 복제 |
| 사용 중인 PCG 데이터 에셋 | 서버 | `AP1GameState::ActivePCGDataAsset` 복제 |

* 모든 판정(클리어, 정화, 보스 처치, 포탈 진입)은 **서버 권한**에서만 수행된다.

---

## 12. 데이터 에셋 레퍼런스 (`UP1DungeonPCGDataAsset`)

`BP_P1GameMode`의 `DefaultPCGDataAsset`에 할당하여 사용한다.

| 카테고리 | 주요 항목 |
| :--- | :--- |
| **1_Layout** | `DimensionsConfig`, `DefaultTotalFloors`(5), `MidRoomCountRange`, `RewardRouteCountRange`, `TargetEmotions`(시퀀스 미지정 시 폴백) |
| **2_Themes** | `DefaultThemeAsset`, `ThemeMeshMap` |
| **3_SubGrid** | `SubGridSpacingCm`(200), `DoorwayClearanceCm`(400) |
| **4_PlayerSpawn** | `PlayerStartClass`, `PlayerFormationSpacingCm`, `PlayerBackOffsetFromCenterCm` |
| **5_Enemies** | `RoomEncounterSpawnerClass`, `CombatDirectorConfig`, `SwarmEnemyPool`, `SkirmishEnemyPool`, `StatueEnemyPool`, ScarecrowGate 확률 2종 |
| **6_Objects** | `DoorwayGimmickPool`/확률, `BlockingScarecrowClass`, `ExtraScarecrowClass`, `ExitBlockingDistanceCm`, `BarricadeActorClass`, `RewardChestPool`/확률/감쇠 |
| **7_FinalRoom** | `FilterMountPointClass`, `GimmickNodeClass`, `FinalSwarmEnemyPool`, `FinalSwarmBaseCount`(8), `EmotionBossMap`, `MidBossMonsterPool`, `BossMonsterPool`, `DefaultBossClass`, `NextFloorPortalClass`, 보스/포탈 오프셋 |

* 적 풀 항목은 `{EnemyClass, SpawnWeight}` 가중치 구조이다.

---

## 13. 미구현 · 검토 필요 항목

> [!NOTE]
> 아래 항목은 구버전 기획에 있었거나 현행 코드와 기획 사이에 차이가 있는 부분이다. 확정 후 본문에 반영한다.

| # | 항목 | 현황 | 검토 사항 |
| :--- | :--- | :--- | :--- |
| 1 | **제한 시간** | 층 시작 시 300초 타이머가 시작되지만 시간 초과 시 처리 없음 (로그만 출력) | 층별/시퀀스별 제한 시간 유지 여부, 초과 시 실패 처리 방식 |
| 2 | **StageRarity** | PCG 경로에서는 스테이지 설정이 없어 드롭 등급이 기본값(1)으로 고정 | 시퀀스 행 또는 층 진행도 기반 등급 상승 규칙 |
| 3 | **적 등급별 스펙 랜덤화** | 구버전의 약한/중간/보스 등급별 스탯·크기 50~120% 랜덤 및 스킬 수 제한은 PCG 스폰에 미적용 | 방 아키타입·층 진행도와 연동할지 여부 |
| 4 | **비전투 층 (이벤트/상점/퍼즐)** | 미구현 | PCG 층 사이에 특수 층(또는 특수 방)으로 편입할지 여부 |
| 5 | **방 개수 범위** | 데이터 에셋의 `MidRoomCountRange`/`RewardRouteCountRange`가 있으나 생성기는 2~7 / 0~2로 고정 사용 | 데이터 에셋 값을 실제로 반영하도록 연결 |
| 6 | **전환 UI 키** | 층 전환 UI 호출 시 스테이지 키가 임시값으로 고정 | 시퀀스명/층 번호 표시용 키로 교체 |
| 7 | **여과기 슬롯 순차 전개 / 마운트 쿨다운 30초** | 구버전 기획 | 현행 마운트 상호작용에 적용 여부 확인 |
| 8 | **노드 등장 시 여과기 강제 수확** | 구버전 기획 (기능은 GameMode에 존재) | PCG 구조에서는 기믹 노드 층에 마운트 스팟이 없으므로 규칙 폐기 여부 |
| 9 | **진입 함수 정식화** | `Debug_CreatePCGLevel` 사용 중 | 정식 이름으로 변경 및 마을 진입점 연결 |
| 10 | **테마 배정 규칙** | 테마 스케줄 기능은 있으나 층별 테마 기획 미정 | 시퀀스별/층별 테마 지정 방식 |

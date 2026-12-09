# 한글화 파일과 참조 대장

이 대장은 애드온 파일과 원본의 이름 정의를 연결하고 2026-12-04 최초 구현, 2026-12-05의 잠수함 50척 대응과 2026-12-09의 100척 대응을 기록한다. 현재 수량은 2026-12-09 원본 작업 트리를 기준으로 한다. 최초 문서화와 후속 구현을 구분하며, 검증 결과는 [구현 기록](IMPLEMENTATION_RESULT.md), 번역의 의미와 보존 규칙은 [한글화 범위](LOCALISATION_SCOPE.md)를 따른다.

## 현재 애드온 파일

| 파일 | 현재 역할 | 처리 방향 | 확인 상태 |
|---|---|---|---|
| [사단 이름 목록](../common/units/names_divisions/KOR_names_divisions.txt) | 11개 그룹의 사단명 | 현재 원본에 기존 번역과 한글 제목 11개 반영 | 이름 외 토큰 동일. 원본 주석 복구 |
| [함선 이름 목록](../common/units/names_ships/KOR_ship_names.txt) | 11개 그룹의 함명 | 기존 번역 유지, 금강산·청구·메기 표기 반영 | 이름 외 토큰 동일. 제목 키 11개는 설치 게임의 한국어 정의 사용 |
| [기본 시작 해군 MtG](../history/units/KOR_1936_naval_mtg.txt) | 시작 함대 전체 | 고정 함명 번역이 필요한 범위에서 유지. 현재 원본을 기준으로 이름 외 차이 확인 | 편성·장비·위치를 포함하는 전체 배치표 |
| [기본 시작 해군 legacy](../history/units/KOR_1936_naval_legacy.txt) | 구형 방식 시작 함대 전체 | 위와 동일 | 실제 DLC 분기별 표시·수량 미검증 |
| [추가 잠수함 MtG](../history/units/HOK_KOR_starting_submarines_mtg.txt) | 새 게임의 추가 잠수함 100척·5전대 각 20척 | `KOR_FISH` 한글 표기 70개와 첫 30개의 ` II` 접미어로 고정 함명 100곳 번역 | 2026-12-05 추가, 2026-12-09 100척 대응. 소스 검증은 구현 기록 참고, 실제 실행 미검증 |
| [추가 잠수함 legacy](../history/units/HOK_KOR_starting_submarines_legacy.txt) | MtG 미사용 시 같은 추가 잠수함 100척·5전대 각 20척 | 위와 같은 100개 함명 번역. 함종·설계안·편성 유지 | MtG와 대체 분기. 소스 검증은 구현 기록 참고, 실제 실행 미검증 |
| [국뽕 시작 해군 MtG](../history/units/gookppong_KOR_naval_mtg.txt) | 게임룰 선택 시 함대 전체 | 고정 함명과 항모 공군 참조를 함께 대조 | 전체 배치표. 항모 이름 연결 확인 필요 |
| [국뽕 시작 해군 legacy](../history/units/gookppong_KOR_naval_legacy.txt) | 게임룰 선택 시 구형 함대 전체 | 위와 동일 | legacy 공군의 일부 항모 참조는 별도 확인 대상 |
| [국뽕 공군 BBA](../history/units/gookppong_KOR_air_bba.txt) | 지상·함재기 편성 | 번역한 항모를 찾는 함명 키만 변경 가능. 공군 데이터 유지 | 항모 함명 키 5개 확인 |
| [국뽕 공군 legacy](../history/units/gookppong_KOR_air_legacy.txt) | 구형 공군 편성 | 위와 동일 | 항모 함명 키 5개 확인. 대응 함선 분기 미확인 |
| [옛 게임 시작 처리 보존본](../../test/hok-korean-names-20261204-implementation-01/removed-from-addon/common/on_actions/gookppong_middle_power_on_actions.txt) | 이전 `common/on_actions/gookppong_middle_power_on_actions.txt` | 활성 애드온에서 제외하고 외부 보존. 고정 함명은 현행 helper에서 번역 | 원본의 현행 등록부를 가리는 옛 파일 제거 |
| [전역 인물 이름 보존본](../../test/hok-korean-names-20261204-implementation-01/removed-from-addon/common/names/00_names.txt) | 이전 `common/names/00_names.txt` | 활성 애드온에서 제외하고 외부 보존 | 다른 국가·인물 이름은 원본에 맡김 |
| [일반 장비명 보존본](../../test/hok-korean-names-20261204-implementation-01/removed-from-addon/localisation/korean/korea_equipment_l_korean.yml) | 이전 `localisation/korean/korea_equipment_l_korean.yml` | 활성 애드온에서 제외하고 외부 보존 | 사단·함선명과 관계없는 장비명 덮어쓰기 제거 |
| [descriptor](../descriptor.mod) | 모드 식별·의존성 | 현재 표시 이름 `하오코 함선명,사단명 한글화 모드(씹덕 모드 제작자 개정)`, Workshop ID `3850535282` | 2026-12-09 확인. 이번 잠수함 한글화에서는 기존 사용자 변경 유지 |
| [썸네일](../thumbnail.png) | 모드 표시 이미지 | 그대로 유지 | 이번 번역·정리 대상 아님 |

이름 관련 런타임 덮어쓰기는 기존 11개와 2026-12-05 추가한 잠수함 배치표 2개를 합쳐 총 13개다. 2026-12-09 현재 두 배치표는 각각 100척이며, 원본 대비 번역 문자열은 합계 200곳이다. 이번에 늘어난 번역은 파일별 50곳·합계 100곳이다. MtG·legacy는 대체 분기이므로 실제 증원분은 적용되는 한 분기의 100척이다.

[AGENTS.md](../AGENTS.md)와 `docs/`는 개발 문서다. 배포가 요청되면 런타임 파일과 구분한다. 외부 보존본은 애드온에서 로드하지 않으며, 위 링크는 정리 전 파일의 내용을 확인하기 위한 위치다.

## 원본에서 추가로 확인할 이름 경로

| 기능 | 실제 원본 | 애드온 상태와 처리 방향 |
|---|---|---|
| 구형 함선 이름 | [원본 00_KOR_names.txt](../../hearts_of_korea/common/units/names/00_KOR_names.txt) | [애드온 파일](../common/units/names/00_KOR_names.txt) 추가. 해군 이름 157곳 번역, 공군 데이터와 나머지 토큰 유지 |
| 시작 사단 이름 연결 | [육군 NSB](../../hearts_of_korea/history/units/KOR_1936_land_nsb.txt), [육군 legacy](../../hearts_of_korea/history/units/KOR_1936_land_legacy.txt) | 편제의 이름 그룹과 배치 부대의 번호를 확인하는 읽기 자료. 이름 목록 번역만으로 연결되는 경우 육군 OOB를 추가할 필요 없음 |
| 국뽕 추가 함선 고정 이름 | [원본 고정 함명 helper](../../hearts_of_korea/common/scripted_effects/HOK_refactor_startup_gookppong_middle_power_on_actions_KOR_01_035_research_and_dlc.txt) | [애드온 helper](../common/scripted_effects/HOK_refactor_startup_gookppong_middle_power_on_actions_KOR_01_035_research_and_dlc.txt)에 고정 함명만 번역. 두 분기의 SSM 함번·생성 효과·조건 유지 |
| 사건으로 받는 고정 함명 | [원본 kor_events.51 효과](../../hearts_of_korea/common/scripted_effects/HOK_KOR_refactor_event_kor_events_51_option_6_apply_1.txt) | [애드온 helper](../common/scripted_effects/HOK_KOR_refactor_event_kor_events_51_option_6_apply_1.txt)에 한강·압록·두만·영산·소양 반영. 설계안과 생성 효과 유지 |
| 추가 잠수함 고정 이름 | [원본 MtG 배치표](../../hearts_of_korea/history/units/HOK_KOR_starting_submarines_mtg.txt), [원본 legacy 배치표](../../hearts_of_korea/history/units/HOK_KOR_starting_submarines_legacy.txt) | 애드온의 같은 상대 경로에서 고정 함명만 번역. 2026-12-09 원본의 100척·20/20/20/20/20 편성·장비·위치·설계안 참조 유지 |
| 중점의 함선 생산과 설계안 | [함선 건조 효과](../../hearts_of_korea/common/scripted_effects/HOK_KOR_focus_shipbuilding_effects.txt) | `name_group`은 번역할 목록으로 연결된다. 설계안 이름·생산 수량·진척도는 개별 함명 범위에서 제외 |

원본의 사단·함선 목록과 구형 이름 파일은 [런타임 manifest](../../hearts_of_korea/src/runtime_manifest.json)에 등록돼 있다. [원본 조각 안내](../../hearts_of_korea/docs/HOK_RUNTIME_SOURCE_LAYOUT.md)를 통해 읽을 입력과 게임 출력의 관계를 확인한다. 애드온이 원본의 `.part`를 별도로 복제하거나 원본 조립 도구를 수정할 필요는 없다.

구형 이름 파일에는 `submarine`, `destroyer`, `light_cruiser`, `heavy_cruiser`, `battle_cruiser`, `battleship`, `carrier`와 공군 이름이 같은 `KOR` 블록 안에 있다. 해군 부분만 번역하더라도 필요한 전체 파일 문맥과 다른 데이터는 원본대로 유지해야 한다.

## 배치표와 생성 효과의 비교 기준

기본 해군 배치표는 [한국 국가 이력](../../hearts_of_korea/history/countries/KOR%20-%20Korea.txt)의 `set_naval_oob`에서 선택한다. 국뽕 해군·공군 배치표는 [국뽕 병력 처리 helper](../../hearts_of_korea/common/scripted_effects/HOK_refactor_startup_gookppong_on_actions_KOR_02_036_armed_forces.txt)의 `load_oob`에서 DLC별로 선택한다.

추가 잠수함 배치표는 [원본 추가 잠수함 helper](../../hearts_of_korea/common/scripted_effects/HOK_KOR_starting_submarines_effects.txt)의 `load_oob`에서 MtG·legacy 중 하나를 선택한다. 일반·중견국 시작은 [원본 on_action](../../hearts_of_korea/common/on_actions/HOK_KOR_starting_navy_on_actions.txt), 국뽕 시작은 기존 병력 처리 helper를 통해 같은 생성 helper를 호출한다. 이 호출부·조건·기술·설계안 생성·일회 지급 표식은 원본에 맡기고 애드온에는 복제하지 않는다.

다음은 각 해군 파일에서 `ship = {`가 있는 행을 읽기 대조한 결과다. 실제 게임의 전체 함선 수가 아니며, 추가 생성 효과·로드 경로·중복 실행 여부까지 입증하지 않는다.

| 해군 배치표 | 원본 | 현재 애드온 |
|---|---:|---:|
| `KOR_1936_naval_mtg.txt` | 21 | 21 |
| `KOR_1936_naval_legacy.txt` | 21 | 21 |
| `HOK_KOR_starting_submarines_mtg.txt` | 100 | 100 |
| `HOK_KOR_starting_submarines_legacy.txt` | 100 | 100 |
| `gookppong_KOR_naval_mtg.txt` | 93 | 93 |
| `gookppong_KOR_naval_legacy.txt` | 90 | 90 |

MtG·legacy는 서로 다른 적용 분기다. 93과 90을 같은 값으로 맞추거나, 모든 행 수를 합쳐 시작 함선 수로 보고하지 않는다. 같은 행 수는 이름 외 코드가 동일하다는 검증도 대신하지 않는다. 2026-12-04 실제 게임의 기본 함선 21척 대조는 이 추가 잠수함 변경 전의 결과이며, 2026-12-09 현재 100척 증강 구성의 전체 함선 수는 이번에 게임으로 확인하지 않았다.

국뽕 추가 함명 helper에는 DLC 대체 분기별로 고정 함명 11개가 있다. 두 분기를 합쳐 22척을 생성한다고 계산하지 않는다. [kor_events.51](../../hearts_of_korea/events/korea__053_kor_events_51.txt)이 호출하는 사건 효과에는 대체 분기별로 한강·압록·두만·영산·소양의 고정 함명 5개가 있다. 해당 함명만 번역하고 `Hangang Class` 설계안 연결과 생성 효과를 보존한다.

## 옛 초기화 파일의 덮어쓰기

구현 전 애드온과 원본은 `common/on_actions/gookppong_middle_power_on_actions.txt`라는 같은 상대 경로를 가졌다. [현행 원본 등록부](../../hearts_of_korea/common/on_actions/gookppong_middle_power_on_actions.txt)는 기능별 helper 9개를 호출하지만, 옛 애드온 파일에는 연구 슬롯 증가, 기술 지급, 편제·사단 삭제, 건물 추가, 부대 생성 등이 직접 들어 있었다.

옛 애드온 파일이 우선 적용되면 현행 원본의 helper 호출부를 가릴 수 있어, 이번 정리에서 옛 파일을 활성 폴더 밖으로 옮겼다. 고정 함명은 분리된 현행 정의에서만 변경했다. 이름을 바꾼 별도 초기화 파일이나 추가 생성 로직을 만들지 않았다.

## 항모 이름과 공군 배치 참조

원본과 애드온의 국뽕 공군 BBA·legacy 파일은 각각 다음 함명 키를 사용한다. 이 키는 장식용 제목이 아니라 배치 대상 함선을 연결하는 값이다.

| 원본 함명 키 | 현재 애드온 키 | 처리 방향 |
|---|---|---|
| `ROKS Baekdusan` | `ROKS 백두산` | 해군 OOB의 해당 함명과 함께 유지 |
| `ROKS Hanrasan` | `ROKS 한라산` | 위와 동일 |
| `ROKS Geumgangsan` | `ROKS 금강산` | 위와 동일 |
| `ROKS Dokdo` | `ROKS 독도` | 실제 적용 분기의 해당 함선과 연결 확인 |
| `ROKS Marado` | `ROKS 마라도` | 위와 동일 |

MtG 국뽕 해군 배치표에는 이 다섯 항모 이름이 있다. legacy 해군 배치표에서 확인한 항모는 백두산·한라산·금강산이며, legacy 공군 파일의 독도·마라도 참조는 원본에도 존재한다. 다른 생성 경로나 실제 적용 분기까지 확인되지는 않았으므로 이를 번역이 만든 오류로 확정하지 않는다. 한글화 작업에서 임의로 함선을 추가하거나 항공기를 삭제하지 않는다.

## 이름별 검토 항목

| 항목 | 근거 | 처리 상태 | 다음 확인 |
|---|---|---|---|
| 사단 목록 제목 | 원문 `Infantry Divisions` 등 | 수정 반영 | 11개 제목 한글화. 사용 조건과 번호 체계 유지 |
| 항모 목록 `금상산` | `KOR_CV_HISTORICAL`의 세 번째 `unique`, 원문 `Geumgangsan` | 수정 반영 | `금강산`으로 정리 |
| BB `Cheong-gu`, 어류 `Megi` | 기존 BB 25번 `대한민국`, 기존 어류 `매기` | 수정 반영 | 각각 `청구`, `메기`. BC의 `Daehanminguk`은 `대한민국` 유지 |
| 함선 목록 제목 키 | `NAME_THEME_*` | 의도적 유지 | 설치 게임 Korean 파일에서 11개 한국어 정의 확인. 키·의존 구조 유지 |
| 구형 해군 이름 | `00_KOR_names.txt` | 수정 반영 | 해군 이름만 변경한 소스 검사 통과. legacy 실제 실행은 별도 |
| 고정 함명 | 해군 OOB와 국뽕 helper의 직접 문자열 | 수정 반영 | 이름·항모 참조 외 토큰 동일. 적용 분기별 실제 검증은 구현 기록 참고 |
| 추가 잠수함 고정 함명 | `HOK_KOR_starting_submarines_mtg.txt`·`HOK_KOR_starting_submarines_legacy.txt` | 2026-12-09 100척 대응 반영 | 같은 100개 함명을 기존 `KOR_FISH` 한글 표기와 원본 ` II` 접미어로 번역. DLC별 100척·이름 외 데이터 보존. 이번 실제 게임 실행 없음 |
| 사건 고정 함명 | `kor_events.51`의 효과 helper | 수정 반영 | 이름 외 호출·조건·설계안·생성 효과 동일. 정상 사건 진행은 미검증 |
| 편제명·함급·설계안명 | `division_template`, `version_name`, `equipment_variant` | 기본 범위에서 제외 | 실제 참조를 유지하고 별도 요청 없이는 번역 범위를 확대하지 않음 |
| 의존 모드 이름·선언 버전 | 양쪽 descriptor | 의존 이름 수정 | 로컬 원본의 표시 이름에 맞추고 애드온의 기존 선언 버전 유지 |
| 원문 해석이 애매한 기존 표기 | `King Geunsugu`, `Yeongil`, `Hapibin`, `Ahndo` 등 | 의도적 유지 | 이번에는 불확실한 재해석을 하지 않음. 별도 근거가 생기면 원래 이름의 정체성을 기준으로 검토 |

이 대장은 확인한 한국 사단·함선 경로를 다룬다. 전체 이벤트·모든 국가·모든 게임룰의 이름이 조사됐다는 보증은 아니다. 구현 중 관련된 추가 사용처가 발견되면 그 항목과 처리 이유를 여기에 보완한다.

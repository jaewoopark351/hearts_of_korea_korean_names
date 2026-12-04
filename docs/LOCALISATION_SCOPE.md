# 사단명과 함선명 한글화 범위

표시 이름을 한글로 바꾸고, 그 이름이 연결되는 참조를 유지한다. 이름을 정하는 목록과 부대를 만드는 코드의 역할을 구분하면 초기 편성과 수량을 바꾸지 않고 번역할 수 있다. 작업의 출발점은 [파일과 참조 대장](FILE_COVERAGE.md)이다.

## 이름 종류별 범위

| 종류 | 위치와 연결 | 처리 범위 |
|---|---|---|
| 사단 이름 목록 | `common/units/names_divisions/`의 그룹과 번호 | 목록 제목, 실제 사단 이름, 기본 이름 형식 |
| 함선 이름 목록 | `common/units/names_ships/`의 함종별 그룹 | 개별 함명과 기본 이름 형식. 목록 제목은 현지화 키의 실제 표시도 확인 |
| 시작 사단명 | 육군 배치표의 `division_name`과 편제의 `division_names_group` | 이름 목록으로 연결되는 이름을 번역. 배치 사단을 새로 만들지 않음 |
| 시작 함선명 | 해군 배치표의 `ship` 안에 직접 적힌 `name` | 개별 함명만 번역하고 함종·설계·장비·위치·구성을 유지 |
| 효과로 생성되는 고정 함명 | 해당 `create_ship`의 `name` | 실제 이름 정의만 다루고 생성 효과·조건·호출 순서를 유지 |
| 구형 방식의 함선 이름 | 원본 `common/units/names/00_KOR_names.txt`의 해군 부분 | 필요한 함종 이름만 검토하고 함께 들어 있는 공군 데이터는 유지 |
| 함선 이름으로 연결되는 참조 | 항모 공군 배치의 함명 키 등 | 번역한 함명과 정확히 일치시킴. 항공기 구성·장비·수량은 유지 |

인물·에이스·작전명, 일반 장비명, 함급·설계안 이름, 항공대 이름과 함대·태스크포스 이름은 기본 번역 범위에 추가하지 않는다. 기존 파일에 이 이름들이 함께 있어도 개별 사단명·함선명과 구분한다.

## 표시 이름과 식별자

다음 값은 이름과 연결되는 식별자나 규칙이다. 한글화를 이유로 바꾸지 않는다.

- `KOR_INF_01` 같은 그룹 ID와 국가 태그
- `for_countries`, `division_types`, `ship_types`, `can_use`와 그 조건
- 항목 번호, 번호 순서, `link_numbering_with`와 번호 공유 관계
- 편제 참조, 장비·설계안 참조, 생성 조건과 효과의 실행 순서

시작 육군 배치표는 `division_name = { is_name_ordered = yes name_order = ... }`와 편제 참조를 사용한다. 편제의 `division_names_group`이 이름 목록에 연결되므로 시작 사단의 이름도 목록 번역의 영향을 받을 수 있다. 반면 `division_template`의 `name = "Bobyeong-Sadan"`은 다른 코드가 편제를 찾는 값이기도 하다. 이 값을 일반 사단명처럼 일괄 번역하지 않는다.

함선 실명 `ROKS Chungmugong Yi Sunshin`과 설계안 이름 `Chungmugong Yi Sunshin Class`도 별개다. `version_name`과 `equipment_variant`는 필요한 장비를 찾는 참조이므로 개별 함명 번역에서 그대로 둔다.

## 표기 규칙

1. 원본이 가리키는 인물·지역·부대 별명을 유지하면서 한글로 옮긴다. 원문이 불분명하면 임의의 다른 이름으로 대체하지 않고 검토 대상으로 남긴다.
2. 기존 번역에서 같은 이름은 같은 표기를 쓴다. 목록의 함명, 시작 함명, 효과로 생성되는 함명과 항모 배치 참조를 함께 대조한다.
3. `%d` 등 번호 치환과 따옴표 escape를 보존한다. `제4%d...`처럼 고정 숫자가 함께 들어 있으면 그 숫자도 검토 없이 지우지 않는다.
4. `ROKS`, `SS-1` 등 접두어·함번은 한글이 아니라는 이유만으로 미번역으로 판정하지 않는다. 원본의 표기 체계를 유지한다.
5. 실제 파일명과 내부 ID를 한글로 바꾸지 않는다. 같은 이름이 포함돼 있어도 주석·참조·표시값의 역할을 구분한다.

| 원문 예시 | 한글 표기 예시 | 보존할 값 |
|---|---|---|
| `Je %d Bobyeong-Sadan 'Jeon-jin'` | `제%d보병사단 '전진'` | `%d`, 항목 번호와 그룹 ID |
| `Donghae` | `동해` | 이름 목록의 번호·순서와 함종 연결 |
| `ROKS Baekdusan` | `ROKS 백두산` | 동일 함선을 가리키는 공군 배치 참조 |

이 표는 기존 원문과 번역의 대응 예시다. 모든 이름의 번역이나 실제 표시가 확인됐다는 뜻은 아니다.

## 사단 이름 그룹

[현재 사단 이름 파일](../common/units/names_divisions/KOR_names_divisions.txt)의 11개 그룹은 아래 원문 제목을 한글 제목으로 변경했다. 그룹 ID와 실제 사용 조건은 유지한다.

| 그룹 ID | 원문 목록 제목 | 현재 한글 제목 |
|---|---|---|
| `KOR_INF_01` | `Infantry Divisions` | 보병사단 |
| `KOR_CAV_01` | `Cavalry Divisions` | 기병사단 |
| `KOR_ARM_01` | `Armored Divisions` | 기갑사단 |
| `KOR_MEC_01` | `Mechanized Divisions` | 기계화보병사단 |
| `KOR_ART_01` | `Artillery Brigades` | 포병여단 |
| `KOR_MAR_01` | `Marine Divisions` | 해병사단 |
| `KOR_MNT_01` | `Mountain Division` | 산악사단 |
| `KOR_PAR_01` | `Paratrooper Divisions` | 공수사단 |
| `KOR_GAR_01` | `Garrison Brigades` | 경비여단 |
| `KOR_CAV_02` | `Manchurian Cavalry` | 만주기병사단 |
| `KOR_INF_02` | `Penal Battlegroup` | 집행유예전투단 |

`KOR_CAV_02`의 `KOR_proclaim_federation_of_balhae`와 `KOR_INF_02`의 `KOR_aeguk_gongchae` 중점 조건은 이름 목록의 사용 조건이며 번역 대상이 아니다. 실제 부대 편성이나 중점 효과도 변경하지 않는다.

## 함선 이름 그룹

[현재 함선 이름 파일](../common/units/names_ships/KOR_ship_names.txt)에는 다음 11개 그룹이 있다.

| 그룹 ID | 이름 주제·용도 |
|---|---|
| `KOR_DD_HISTORICAL` | 구축함 |
| `KOR_CL_HISTORICAL` | 경순양함 |
| `KOR_CA_HISTORICAL` | 중순양함 |
| `KOR_PZ_HISTORICAL` | 해방함 |
| `KOR_BC_HISTORICAL` | 순양전함 |
| `KOR_BB_HISTORICAL` | 전함 |
| `KOR_CVL_HISTORICAL` | 경항공모함 |
| `KOR_CV_HISTORICAL` | 항공모함 |
| `KOR_SS_HISTORICAL` | 잠수함 |
| `KOR_TB_HISTORICAL` | 어뢰정 계열 |
| `KOR_FISH` | 어류 이름을 쓰는 잠수함 |

그룹 제목은 `NAME_THEME_HISTORICAL_DESTROYERS` 같은 현지화 키를 사용한다. 설치 게임의 `localisation/korean/designer_l_korean.yml`에 관련 11개 키의 한국어 정의가 있음을 확인했다. 키를 그대로 유지하며 별도 현지화 파일을 추가하지 않았다. 다른 언어·의존 모드 구성으로 바꾸면 실제 정의와 표시를 다시 확인한다.

## 현지화 형식

이름 목록의 직접 문자열과 `.yml` 현지화 키는 같은 방식으로 처리된다고 가정하지 않는다. 키가 지원되는 문맥에서만 해당 키의 값을 번역한다. `.yml`을 다룰 때는 UTF-8 BOM, 언어 헤더, 키, `$KEY$`, 색상·아이콘·변수 토큰, `\n`, escape를 보존하고 일반 YAML 포매터를 적용하지 않는다.

원본의 Korean·legacy English 채널 계약은 [원본 현지화 기록](../../hearts_of_korea/docs/incidents/2026-09-01-localisation-contract.md)을 따른다. 애드온에서 필요한 관련 키만 확인하며, 두 채널을 만들기 위해 일반 장비명 파일 전체를 복사하지 않는다.

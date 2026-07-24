# Palantir Foundry Ontology 매뉴얼 종합 정리

> 이 문서는 Palantir 공식 문서(https://www.palantir.com/docs/foundry/ontology/overview/ 및 연결된 하위 섹션 전체)를 조사하여 한국어로 정리한 참조 문서입니다.
> 수집 방식: 공식 문서(palantir.com/docs/foundry)를 대상으로 한 웹 검색 결과 약 180건 (2026-07 기준).
> 커버 범위: Ontology 개요·핵심 개념, 객체/링크/속성/인터페이스, 액션 타입, 펑션, Object Storage(백엔드·인덱싱), 보안·권한, REST API·OSDK, 소비 애플리케이션, AIP 연계, 설계 모범 사례, 주요 제한치.

---

## 목차

1. [온톨로지란 무엇인가](#1-온톨로지란-무엇인가)
2. [핵심 개념 (Core Concepts)](#2-핵심-개념-core-concepts)
3. [객체 타입 (Object Types)](#3-객체-타입-object-types)
4. [속성 (Properties)](#4-속성-properties)
5. [링크 타입 (Link Types)](#5-링크-타입-link-types)
6. [인터페이스 (Interfaces)](#6-인터페이스-interfaces)
7. [공유 속성과 값 타입](#7-공유-속성과-값-타입)
8. [액션 타입 (Action Types)](#8-액션-타입-action-types)
9. [온톨로지 편집의 저장 구조](#9-온톨로지-편집의-저장-구조)
10. [펑션 (Functions)](#10-펑션-functions)
11. [백엔드 아키텍처 — Object Storage V2](#11-백엔드-아키텍처--object-storage-v2)
12. [보안과 권한](#12-보안과-권한)
13. [REST API와 OSDK](#13-rest-api와-osdk)
14. [온톨로지를 소비하는 애플리케이션](#14-온톨로지를-소비하는-애플리케이션)
15. [AIP와 온톨로지](#15-aip와-온톨로지)
16. [온톨로지 설계 모범 사례](#16-온톨로지-설계-모범-사례)
17. [주요 수치 제한 요약](#17-주요-수치-제한-요약)
18. [주요 문서 URL 인덱스](#18-주요-문서-url-인덱스)

---

## 1. 온톨로지란 무엇인가

- Foundry Ontology는 **"조직의 운영 계층(operational layer)"** 이다. 플랫폼에 통합된 디지털 자산(데이터셋, 가상 테이블, 모델) 위에 놓여, 이를 현실 세계의 대상 — 공장·설비·제품 같은 물리적 자산부터 고객 주문·금융 거래 같은 개념까지 — 과 연결한다. 많은 조직에서 **"조직의 디지털 트윈"** 역할을 한다.
- 온톨로지는 두 요소군으로 구성된다:
  - **시맨틱(semantic) 요소** — 객체(objects), 속성(properties), 링크(links). 기존 데이터소스를 객체/속성/링크로 매핑하여 조직의 "명사"를 정의한다.
  - **키네틱(kinetic) 요소** — 액션(actions), 펑션(functions), 동적 보안(dynamic security). 조직의 "동사", 즉 조직의 통제·거버넌스를 준수하면서 변화를 일으키는 수단이다. 액션 타입은 운영자로부터 데이터를 수집하거나 기존 시스템과 연결된 의사결정 프로세스를 오케스트레이션하고, 펑션은 임의 복잡도의 비즈니스 로직을 작성·발전시키는 수단이다.
- **의사결정 중심(decision-centric) 철학**: 온톨로지는 "데이터가 아니라 기업의 의사결정을 표현"한다. 의사결정의 구성 요소인 **데이터·로직·액션·보안** 4가지를 하나의 소프트웨어 시스템에 통합한다. 전통적 데이터 아키텍처는 의사결정에 들어가는 추론과 후속 액션을 포착하지 못해 학습과 AI 도입을 제한한다는 문제의식에서 출발한다.
- 각 조직의 온톨로지는 변화하는 조건·목표·결정의 **실시간 표현**이며, "AI 활용이 기업의 현실에 앵커링되도록" 보장한다. 사람과 AI 에이전트가 같은 기반 위에서 협업하게 한다.
- 보안 관점: 사람과 AI의 액션은 시나리오로 안전하게 스테이징될 수 있고, **데이터·로직 프리미티브와 동일한 접근 통제**로 거버닝되며, 모든 엔터프라이즈 기반 시스템으로 안전하게 라이트백된다. 마킹(marking)·목적(purpose)·역할(role) 기반 정책과 동적 리니지를 결합할 수 있다.

## 2. 핵심 개념 (Core Concepts)

| 개념 | 정의 |
|---|---|
| **객체 타입 (Object type)** | 실세계 엔티티/이벤트의 스키마 정의. 데이터셋에 비유: 객체 타입=데이터셋, 객체=행, 속성=열, 속성값=필드. 예: `Airport` 타입의 객체 JFK, LHR |
| **객체 (Object)** | 객체 타입의 단일 인스턴스 |
| **속성 (Property)** | 객체 타입 특성의 스키마 정의 |
| **링크 타입 (Link type)** | 두 객체 타입 간 관계의 스키마 정의 |
| **링크 (Link)** | 같은 온톨로지 안 두 객체 간 관계의 단일 인스턴스 |
| **액션 타입 (Action type)** | 사용자가 한 번에 수행하는 객체·속성값·링크 변경 집합의 정의. 제출 시 발생하는 부수효과 포함 |
| **펑션 (Function)** | 입력 파라미터를 받아 출력을 반환하는 코드 로직. 객체·객체셋을 입력으로 받고 속성값을 읽으며 액션 타입과 앱 전반에서 사용 가능 |
| **인터페이스 (Interface)** | 객체 타입의 "형태(shape)와 능력(capabilities)"을 기술하는 온톨로지 타입 — 객체 타입 다형성 제공 |

## 3. 객체 타입 (Object Types)

### 생성 (Ontology Manager)
- 진입: Ontology Manager 홈의 "Create your first object type" 또는 우측 상단 **New > Create object type**.
- **데이터소스 단계**: 기존 Foundry 데이터소스를 선택하면 메타데이터가 자동 입력되고 **모든 컬럼이 속성으로 자동 매핑**된다(불필요한 것은 이후 제거 가능).
- 하나의 데이터소스는 **하나의 객체 타입만** 백킹할 수 있다.
- 데이터소스가 없으면 빈 데이터셋 생성 위치를 지정하고 진행 가능 — 객체 권한이 백킹 데이터소스 위치로 결정되기 때문. 이렇게 만들면 액션으로만 데이터가 쌓이는 **편집 전용(edits-only) 객체 타입**이 된다.
- **속성 단계**: 최소 1개 속성 필수(기본 키 때문). 지정 사항:
  - **기본 키(Primary key)**: 데이터소스의 모든 레코드에서 유일한 속성. 파이프라인 로직에서 **결정적(deterministic)** 으로 생성할 것을 권장.
  - **타이틀 키(Title key)**: 사람이 읽는 표시 이름 역할의 속성.

### 백킹 데이터소스
- 지원: **Foundry 데이터셋**, **제한 뷰(restricted view)**, **Foundry 스트림**. 미디어셋과 타임시리즈 싱크는 각각 미디어 레퍼런스/타임시리즈 속성을 백킹(데이터소스 수 제한에 미포함).
- **객체 타입당 데이터소스 최대 70개** (객체 스토리지에 싱크되는 것만 카운트).
- **다중 데이터소스 객체 타입(MDO)**: 데이터셋·제한 뷰만 가능, 스트리밍 소스 불가. 사용자 편집·materialization 지원.
- **스트림 백킹 객체 타입**: OSv2에서 초~분 단위 저지연 인덱싱. "최신 업데이트 승리(most recent update wins)" 전략 — 모든 스트림을 changelog 스트림으로 취급. 제약: 사용자 편집 미지원(저지연·저처리량 쓰기용 direct datasources 기능 예외), 스트림 데이터소스가 있는 객체 타입에는 액션 미지원.
- 백킹 데이터소스의 **컬럼명은 속성의 백킹 컬럼명과 정확히 일치**해야 한다. 원시 백킹 컬럼으로 MapType/StructType은 사용 불가.

### 메타데이터
- 표시 이름 / 복수형 표시 이름 / 아이콘(그림+색) / 그룹(분류 라벨) / 설명 / **ID(API 이름)** / RID(자동 생성 리소스 식별자).
- **API 이름 규칙**: 객체 타입은 대문자로 시작하는 PascalCase 영숫자 1–100자, 전체 객체 타입에서 유일. 속성은 문자로 시작 권장, 1–100자, 타입 내 유일. 예약어: `ontology`, `object`, `property`, `link`, `relation`, `rid`, `primaryKey`, `typeId`, `ontologyObject`.
- **상태(Status)**: Experimental(신규 기본값) / Active(운영 사용 중 — 파괴적 변경 불가, API 이름 변경 불가) / Deprecated(사유·삭제 기한·대체 리소스 명시) / Example(교육용) / Promoted(온톨로지 소유자가 검증한 핵심 리소스, 객체 타입 전용).
- **가시성(Visibility)**: prominent(앱이 우선 표시) / normal / hidden(앱에 미표시).
- 속성 메타데이터 변경은 대상 객체 타입의 **재인덱싱** 후 반영된다.
- 규모: 객체 타입당 속성 최대 **2,000개**. OSv2에서 객체 수 자체는 무제한.

## 4. 속성 (Properties)

### 베이스 타입
데이터셋 필드 타입 중 **Map, Binary 제외** 전부 사용 가능:

| 베이스 타입 | 비고 |
|---|---|
| Boolean, Byte, Short, Integer, Long | 스칼라 |
| Double, Float, Decimal | 실수/십진 |
| String | 12MB 초과 시 미디어 레퍼런스 사용 |
| Date, Timestamp | |
| Geopoint | `{lat},{lon}` 문자열(WGS 84) 또는 Geohash |
| Geoshape | GeoJSON Geometry 문자열(RFC 7946) — LineString, Polygon, Multi* 등 |
| Attachment | 객체에 파일 저장 |
| Vector | 시맨틱 검색용 벡터. 배열 불가 |
| Time series | 타임스탬프 값 이력. 배열 불가 |
| Media reference | 미디어셋 내 항목 참조 |
| Cipher text | Cipher로 암호화된 문자열 |
| Struct | 다중 필드 스키마 속성. **깊이 1, 중첩 불가**, 최소 1개 필드 |
| Array | Vector·Time series 제외 모든 타입의 배열 |

- Struct 필드 타입: BOOLEAN, BYTE, DATE, DECIMAL, DOUBLE, FLOAT, GEOPOINT, INTEGER, LONG, SHORT, STRING, TIMESTAMP. 인덱싱 주의: struct 배열은 Elasticsearch object 필드처럼 인덱싱되어 조건이 struct 단위가 아니라 독립적으로 매칭된다.
- OSv2는 중첩 배열 불가.

### 인덱싱 시 데이터 제약 (OSv2)
- 데이터소스별 기본 키 유일성: 한 트랜잭션 내 중복 → 인덱싱 실패; 트랜잭션 간 중복 → 나중 것이 승리.
- **NaN, ±Infinity 불가. 빈 문자열 불가**(OSv1은 조용히 null 변환했음). 배열에 null 요소 불가.
- 문자열 12MB 초과 → 미디어 레퍼런스, 배열 100,000 요소 초과 → 링크 타입으로 모델링.
- 배치 백킹: 위반 시 인덱싱 잡 실패. 스트림 백킹: 위반 레코드 드롭.

### 메타데이터·표시
- **렌더 힌트(Render hints)**: searchable / sortable / aggregatable 등 앱에의 사용 지시. 불필요한 힌트를 끄면 재인덱싱 성능 향상.
- **타입 클래스(Type classes)**: 앱이 해석하는 추가 메타데이터(속성·링크 타입·액션 타입에 부여 가능).
- **가시성**: prominent / normal / hidden.
- **값 포매팅**: 숫자·날짜/시간·사용자 ID·리소스 ID 포맷.
- 다중 속성 선택 후 **일괄 편집** 지원(베이스 타입, 타입 클래스, 렌더 힌트, 가시성, 포매팅).

### 특수 속성
- **편집 전용 속성(Edit-only properties)**: 백킹 데이터셋 컬럼에 매핑되지 않는 속성. 원본 데이터셋 수정 없이 사용자 입력 정보를 저장. 편집이 항상 무조건 적용된다(일반 속성은 조건부).
- **파생 속성(Derived properties)**: **링크된 객체로부터 런타임 계산** — 1:1 링크의 속성 표시 또는 1:N 링크 집계(Count, Average, Sum, Min, Max, 근사/정확 카디널리티, 리스트 수집). 링크 순회 최대 **3단계**. **읽기 전용**(액션/펑션으로 편집 불가), 관련 객체 전체의 보안 컨텍스트를 존중.
- **필수 속성(Required properties)** 및 **필수 통제 속성(Mandatory control properties)**: 값 기반 행 수준 보안 통제(12절 참조).
- **타임시리즈 속성(TSP)**: 단일 값 대신 타임스탬프 값 이력 저장. **타임시리즈 싱크**(데이터셋/스트림 백킹)로 지원. 다중 싱크 백킹 시 `seriesId`+`syncRid`를 담은 **qualified series ID**(JSON 문자열) 필요. 내부/외부 보간(interpolation)과 단위 설정 가능(다른 문자열 속성 참조 가능). 센서 객체 타입 패턴 존재. Quiver·Workshop에서 활용.
- **미디어 레퍼런스 속성**: 이미지/영상/오디오/문서를 객체에 연결. 백킹 데이터셋에 미디어 레퍼런스 컬럼이 필요하고, Capabilities 탭에서 미디어 소스 구성. 미디어 레퍼런스 배열은 미지원.

## 5. 링크 타입 (Link Types)

- 링크 타입은 두 데이터셋의 **조인에 비유**되며, 링크는 조인된 행에 해당. 같은 온톨로지 내에서만 가능(온톨로지 간 링크 불가).
- 링크 타입은 **양방향**: 항상 두 측(side)이 있고, 각각 독립적으로 순회 가능하며 **각자 표시 이름과 API 이름**을 가진다. 예: Flight↔Aircraft — `flight.assignedAircraft.get()` vs `aircraft.flights.all()`.
- 카디널리티: **1:1, 1:N, N:M**.

### 구현 방식
1. **외래 키(Foreign key)** — 1:1, 1:N/N:1. 한 객체 타입의 속성(외래 키)이 다른 타입의 **기본 키** 속성을 참조.
2. **조인 테이블 데이터셋** — N:M. 기본 키 쌍을 담은 테이블이 링크를 정의. 어떤 컬럼이 어느 객체 타입의 기본 키인지 매핑. 사용자가 링크를 편집/쓰기하려면 백킹 데이터소스 필요.
3. **중간 객체 타입(Intermediary object)** — 두 엔티티 사이에 중간 객체를 두어 **관계 자체에 대한 메타데이터** 제공. 좌/우 객체와 중간 객체를 잇는 기존 링크를 드롭다운으로 선택.

### 메타데이터
- 측별 표시 이름, "many" 측의 복수형 표시 이름, 측별 API 이름(유일해야 함), 카디널리티, 상태(active/experimental/deprecated), 가시성(prominent/hidden).
- 생성 요건: 양쪽 객체 타입이 이미 존재해야 하며, **링크 타입과 양쪽 객체 타입 모두에 편집 권한** 필요.

## 6. 인터페이스 (Interfaces)

- 인터페이스는 객체 타입의 **형태와 능력**을 기술하는 온톨로지 타입 — 공통 형태의 객체 타입들을 일관되게 모델링/조작(다형성). 객체 타입은 구체(스키마·백킹 데이터셋·인스턴스화 가능), 인터페이스는 추상.
- 구성: **인터페이스 속성**(인터페이스 로컬 정의 권장, 또는 공유 속성), **링크 타입 제약**, **액션 타입 제약**, 메타데이터.
- 하나의 인터페이스를 여러 객체 타입이 구현 가능, 한 객체 타입이 여러 인터페이스 구현 가능.
- **구현(implement)**: 객체 타입이 인터페이스의 공유 속성을 포함하거나, 기존 객체 속성의 **매핑을 선언**. 필수 속성·필수 링크 제약·필수 액션 제약을 모두 충족해야 한다. 양쪽에 있는 공유 속성은 자동 매핑.
- **확장(extend)**: 인터페이스는 다른 인터페이스(들)를 상속 — 공유 속성·링크 제약·액션 제약을 물려받음. 다중·다단 상속 가능.
- **인터페이스 링크 타입 제약**: 링크 대상(인터페이스 또는 객체 타입), 카디널리티(ONE/MANY), 필수 여부로 정의. 대상이 인터페이스면 추상↔추상 관계(예: Facility↔Alert), 객체 타입이면 구체 관계.
- 메타데이터: API 이름, 상태(active/experimental/example/deprecated), 표시 이름, 설명, 아이콘, **searchable 플래그**(인터페이스 전체 객체를 한번에 검색 가능). 제한: searchable 인터페이스는 구현 객체 타입 **50개**까지, non-searchable은 **1,000개**까지.
- 인터페이스 대상 액션 정의 가능(8절 참조).

## 7. 공유 속성과 값 타입

### 공유 속성 (Shared Properties)
- 여러 객체 타입에서 사용 가능한 속성 — 일관된 모델링과 **메타데이터 중앙 관리**. 메타데이터만 공유되고 데이터는 공유되지 않음.
- 공유 속성과 연결된 객체 타입 속성은 상속 메타데이터의 직접 편집이 비활성화됨(타입 클래스는 로컬 추가 가능). Usage 탭으로 사용처 확인, Permissions 탭으로 접근 관리. 삭제 시 모든 사용처가 일반 속성으로 환원.
- 인터페이스 속성 요건 충족 수단 중 하나.

### 값 타입 (Value Types)
- 필드 타입에 메타데이터와 제약을 씌운 **시맨틱 래퍼** — 타입 안전성, 도메인 타입 캡슐화, **재사용 가능한 검증**.
- 정의된 스페이스 내에서만 사용 가능. Value Types Manager 앱에서 생성.
- **제약**: Enum(one-of; String/Boolean/수치형), 범위(min/max; 수치·날짜·문자열·배열), 정규식, RID, UUID.
- **버전 관리**: 이름/설명/API 이름은 자유 변경; **베이스 타입과 제약은 불변** — 제약 변경은 새 버전 생성. 비파괴 변경은 온톨로지에 자동 전파.
- 속성에 적용 시 기존 값이 검증에 실패하면 **객체 타입 인덱싱이 실패**하므로 주의.

## 8. 액션 타입 (Action Types)

액션 타입 = **파라미터 → 규칙 → 제출 기준 → 부수효과 → 액션 로그**. 폼 UI는 정의로부터 **자동 생성**된다(라이트백 로직과 UI를 따로 만들지 않음). 사용자는 "티켓 재할당" 같은 업무 단위로 사고하게 된다.

### 파라미터
- 액션의 입력이자 규칙과 소비 앱(Workshop, Slate, Object Views 등) 사이의 인터페이스.
- 타입: BOOLEAN, DATE, DOUBLE, GEOPOINT, INTEGER, LONG, STRING, TIMESTAMP, 첨부파일, **객체 참조**, **객체 참조 리스트**(벌크 액션), 객체셋, **인터페이스 참조**, **구조체(struct)**.
- 파라미터별 **폼 노출 여부**와 **사용자 편집 가능 여부** 개별 설정.
- **기본값(프리필)**: 고정값, 선택된 객체의 속성, 현재 사용자/현재 시각/현재 객체. Workshop 변수 등 로컬 기본값이 온톨로지 수준 기본값에 우선.
- **드롭다운**: 객체셋에서 허용 값 목록을 구성.
- **조건부 오버라이드(override blocks)**: if(조건)-then(오버라이드) 블록으로 조건부 폼 로직 구현(예: 관리자에게만 "사유" 필드를 필수·표시). 여러 블록 중 **첫 번째 참인 블록만** 실행.
- **Struct 파라미터**: struct 속성은 단일 struct 파라미터로만 생성/수정 가능하며 필드 매핑이 완전해야 함.

### 규칙 (Rules)
- 파라미터를 온톨로지 편집 또는 다른 효과로 변환하는 로직. 종류:
  - **Create object** — 기본 키 필수, 나머지 속성 선택.
  - **Modify object(s)** — 객체 참조 파라미터로 대상 지정. 같은 액션 안에서 생성된 객체는 참조 불가.
  - **Delete link** — N:M 링크 삭제. 외래 키 링크는 Modify로 외래 키 속성을 변경해야 함.
  - **Function 규칙** — 온톨로지 편집 펑션 참조. **펑션 규칙 사용 시 다른 규칙 병용 불가**(펑션이 모든 규칙을 표현 가능하므로).
- 속성값 지정: 파라미터로부터 / 고정값 / 객체 파라미터의 속성으로부터.
- 다중 규칙은 백엔드에서 객체당 하나의 편집으로 컴파일된다.

### 펑션 백드 액션 (Function-backed actions)
- 단순 규칙으로 부족할 때: 여러 연결 객체 동시 수정, 복잡한 로직 기반 수정, 여러 객체 타입 생성·연결.
- 요건: Functions on Objects 저장소, 객체 타입 임포트, 온톨로지 편집 펑션 **발행(publish)**.
- 펑션 선택 시 펑션 입력이 **자동으로 액션 파라미터로 생성**됨. 호환 버전 자동 업그레이드 설정 가능.
- **배치 실행(batched execution)**: 기본적으로 배치 요청은 펑션을 요청당 1회씩 순차 호출 후 원자적 적용. 펑션이 **struct 리스트 하나를 입력**으로 받도록 구성하면 배치 전체를 1회 실행으로 처리. 배치 한도는 액션 1만 건, 배치 실행 미구성 펑션 백드 액션은 **20건**.
- 액션 로그 지원을 위해 백킹 펑션에 **Edits provenance** 구성 필요.

### 제출 기준 (Submission criteria)
- 액션 제출 가능 여부를 결정하는 조건(구 명칭 validations) — 데이터 편집 거버넌스.
- 조건 템플릿: **현재 사용자 기반**(사용자 ID, 그룹 소속 — 직접/상속, 임의 Multipass 속성 — 예: 소속 조직) / **파라미터 기반**(비교 연산, 정규식 — Includes / Does not include / Is equal to).
- 논리 연산자(all/any/none)를 **중첩** 가능. 조건·루트 연산자별 **실패 메시지** 표시 가능.
- 첨부파일·객체셋 파라미터는 제출 기준에서 사용 불가. 제출 기준은 액션 타입 정의 편집 권한과는 독립.

### 폼 구성
- 파라미터는 기본적으로 전부 폼 필드로 표시; 숨김/읽기 전용 개별 설정.
- **섹션**: 제목, 1/2열 레이아웃, 설명, 접기, 숨김, 조건부 오버라이드 지원. 드래그로 배치.
- **인라인 편집**: Object Explorer 결과 뷰, Workshop Object Table 등에서 셀 단위 편집. 조건: 단일 "Modify object" 규칙 또는 펑션 백드 + 모든 수정 속성이 "from parameter".

### 부수효과 (Side effects)
- **알림(Notifications)**: 수신자(객체 속성의 사용자/그룹 ID, 또는 커스텀 펑션)와 내용(템플릿 또는 노티피케이션 빌더 펑션 — 인앱 짧은 알림 + 이메일 제목/본문/링크) 구성. 사용자별 수신 채널 설정 존중.
- **웹훅(Webhooks)**: Data Connection에서 정의(입력 파라미터 → 외부 요청, 응답 → 출력 파라미터). 두 가지 모드:
  - **Writeback 웹훅**: **규칙 실행 전** 호출. 실패 시 온톨로지 변경 없음(외부 시스템과의 트랜잭션성). **1개만** 가능. 출력 파라미터를 후속 규칙에서 사용 가능.
  - **Side effect 웹훅**: 규칙 평가 **후** 실행(베스트에포트). 여러 개 가능, 순서 보장 없음.

### 권한, 편집 모드
- 액션 타입 **정의 편집**: 액션 타입 + 액션이 편집하는 모든 온톨로지 리소스에 대한 편집 권한 필요.
- **적용 시 권한 검사**: 단일 데이터소스 타입 — 객체를 볼 수 있고 제출 기준 통과 시 편집 가능. MDO — 해당 데이터소스 속성값을 볼 수 있어야 그 속성 편집 가능; 객체 삭제는 전체 속성 열람 가능해야 함. 볼 수 없는 데이터소스의 속성은 null로 표시.
- **편집 모드**: "액션을 통해서만 편집" 잠금 또는 액션·Foundry Forms·Object Explorer 직접 편집·API 개방 선택.

### 관측·제한
- 스케일 제한: 벌크 편집 기본 약 1만 객체(초과 시 scale limit failure), 배치 API 20건/1만 건.
- **액션 메트릭**(최근 30일, 준실시간): invalid parameter / scale limit / authentication / side effect 실패 분류. 모니터링 룰: 액션 p95 지속시간, 실패 수 임계값.
- **브랜칭**: 온톨로지/글로벌 브랜치에서 액션 테스트 가능(편집 대상 객체 타입이 브랜치에 인덱싱되어 있어야 함). 브랜치 편집은 메인에 병합되지 않음. 브랜치에서 웹훅·이메일 알림 기본 비활성, 외부 호출 펑션 백드 액션은 기본 실패 처리.

### 액션 로그
- 모든 액션 제출을 온톨로지 객체로 모델링("결정을 데이터로"). 액션 로그 객체 타입은 액션 타입과 1:1 매핑, 편집하지 않은 객체 속성도 저장 가능. Workshop의 Action Log Timeline 위젯으로 "무엇을 누가 언제 바꿨나" 감사.

## 9. 온톨로지 편집의 저장 구조

- 액션 적용 시: **Actions 서비스 → Funnel**로 수정 지시 전달 → Funnel 관리 **큐(오프셋 추적)** → 객체 DB의 라이브 인덱스에 적용. 수정 직후의 읽기는 편집 반영을 보장(read-your-writes).
- 편집은 주기적으로 Funnel 소유의 영속 데이터셋으로 플러시된다. 편집은 백킹 데이터셋이 아니라 **writeback 데이터셋**에 기록되어 원본과 편집본이 모두 보존된다. Funnel은 데이터소스+편집을 합친 **merged dataset**도 자동 유지.
- **충돌 해소**: 기본 전략에서 편집된 속성의 최종 상태는 **항상 사용자 편집이 결정** — 이후 데이터소스가 갱신되어도 편집값 유지, 추가 편집으로만 변경 가능.
- **Materialization**: 데이터소스+사용자 편집을 합친 최신 객체 상태 데이터셋 — 다운스트림 파이프라인/분석·벌크 내보내기용. OSv1의 writeback dataset 개념을 대체(OSv2에서는 선택 사항). 자동 갱신.
- **사용자 편집 이력**: Datasources 탭의 "Track user edit history" 토글 — 되돌려도 삭제/수정 불가능한 **불변 감사 추적**(OSv2, 토글 이후 편집만). Workshop Edit History 위젯으로 표시.

## 10. 펑션 (Functions)

### 개요와 작성
- 운영 컨텍스트(대시보드·앱)에서 빠르게 실행되는 로직. **서버 측 격리 환경**에서 실행.
- 온톨로지 일급 지원: 객체 타입을 프로젝트에 임포트하면 **코드 바인딩 자동 생성**(속성이 TypeScript 인터페이스 필드가 됨).
- 언어 3종:
  - **TypeScript v1** — Code Repositories, 클래스 내 정의 + `@Function()` 데코레이터(`@foundry/functions-api`), `index.ts`에서 export, 명시적 타입 필수, 수치는 `Integer`/`Long`/`Double` 별칭 사용.
  - **TypeScript v2** — Node.js 런타임(fs, crypto 등 코어 모듈), **OSDK 일급 지원**, 리소스 구성 최대 **8 vCPU / 5GB**, `src/functions`에 `export default`. 신규 개발 권장.
  - **Python** — `functions.api`의 `@function` 데코레이터, 태그/릴리스로 발행, OSDK 지원, 로컬 개발 워크플로우 문서화.
- Live Preview(Functions helper)로 발행 없이 즉시 테스트. Jest 기반 단위 테스트(`@foundry/functions-testing-lib` — 객체 스텁, 검색/집계 스텁, 편집 검증, 사용자/그룹/날짜 모킹) 및 디버거 지원.

### Functions on Objects API
- `Objects.search()`로 임포트한 객체 타입 검색. 필터/정렬/집계는 **Searchable 렌더 힌트**가 켜진 속성만 가능.
- **Filters API**: `and`/`or`, 수치·날짜 `range().lt()/gte()` 등, Boolean `isTrue/isFalse`, 지리 `withinDistanceOf/withinPolygon/withinBoundingBox`, 텍스트 `matchAllTokens`/`fuzzyMatchAllTokens`.
- 로딩: `.all()`/`.allAsync()`는 **10만 객체 초과 시 에러**. 요약은 집계, 부분 조회는 정렬+제한 권장.
- **링크 순회(search around)**: 링크 타입이 있으면 객체셋에 search around API 자동 생성(예: Flights → Passengers). 검색당 **최대 3회**. 단일 객체 순회는 `MultiLink`가 되므로 객체셋으로 변환 후 피벗.
- **집계**: `groupBy`(searchable 속성) — `topValues()`(1,000개 초과 시 근사), `byFixedWidths()`, 기간 그룹(Date는 일 단위, Timestamp는 일/시/분/초). **버킷 최대 1만 개**. 차트용 `TwoDimensionalAggregation`/`ThreeDimensionalAggregation` 반환 타입은 Workshop Chart: XY·Quiver에서 사용.

### 온톨로지 편집 펑션
- **핵심**: 편집 펑션을 실행해도 온톨로지가 바뀌지 않는다 — 편집은 실행 중 캡처되어 마지막에 반환되고, **펑션 백드 액션을 통해서만 실제 적용**된다.
- TS v1: `@OntologyEditFunction()` + **void 반환**, `Objects.create()`(기본 키 지정).
- TS v2: `@osdk/functions`의 `Edits` 타입으로 편집 대상 선언 + `createEditBatch()` → `batch.getEdits()` 반환.
- Python: `@function(edits=[MyType])` + 반환 타입 `list[OntologyEdit]`, `FoundryClient().ontology.edits()` 컨테이너(객체는 기본 읽기 전용).

### 실행 환경과 제한
- CPU 30초(네트워크 데이터 로딩 시 60초, TS v1은 변경 불가), 경과 시간 기본 60초(구성 가능, Live Preview는 280초까지), 레거시 메모리 128MB / 서버리스 기본 1024MiB(512–5120 구성), 다운스트림 동시 호출 10개.
- **서버리스**(기본 권장: 실행 시만 과금, 버전별 온디맨드 실행) vs **디플로이드**(상시 컨테이너: GPU, 로컬 캐싱, CPU/메모리/오토스케일링/환경변수/타임아웃 구성; 실행 중 과금).
- 성능: `Promise.all` 병렬화, 배열보다 객체셋 선호.
- **버전 관리**: SemVer, 발행 후 불변. 발행: 커밋 → Tags and releases → Tag and release.
- **쿼리 펑션**(`@Query({apiName})`): 부수효과 없는 읽기 전용, API 게이트웨이로 외부 실행 가능.
- **외부 펑션**: Data Connection 웹훅 호출(egress 정책 필요). 실행 권한: 소스 저장소 Viewer 롤.
- 모니터링: p95 실행시간, 실패 수(사용자 대면/비대면) 룰, 최근 30일 준실시간 통계.

### 플랫폼 내 소비
- **Workshop**: 펑션 백드 변수(의존 변수 변경 시 자동 재계산, 캐싱), Object Table **파생 컬럼**(ObjectSet 입력 → FunctionsMap 반환, 스크롤 시 온더플라이 계산; 파생 컬럼 포함 내보내기는 1만 객체 한도), 차트 집계, Metric Card.
- **파생 속성**(온톨로지 수준, 베타): 객체 배열 → FunctionsMap 펑션을 파생 속성으로 사용(Vertex, Map, Quiver). OSDK TypeScript `withProperties` 지원.
- 기타: Slate 백엔드 로직, 자동화 조건(Boolean 반환 펑션), 알림 콘텐츠 펑션, Notepad 위젯, Pipeline Builder(발행된 Python 펑션), Compute modules.

## 11. 백엔드 아키텍처 — Object Storage V2

### 구성요소
- **Object Data Funnel**: 온톨로지로의 데이터 쓰기를 오케스트레이션하는 마이크로서비스. 데이터소스(데이터셋·제한 뷰·스트림)와 액션의 사용자 편집을 읽어 객체 DB로 인덱싱하고 최신 상태 유지.
- **Object Set Service(OSS)**: 온톨로지 읽기 제공 — 검색·필터·집계·로딩.
- **객체 데이터베이스**: 인덱싱된 객체 데이터를 저장하는 전용 서비스(고속 쿼리 최적화).
- 인덱싱·쿼리 서브시스템 분리로 **수평 확장**. Search Around·라이트백 최적화 인덱스 포맷.

### 인덱싱
- **증분 인덱싱 기본**: 모든 신규 트랜잭션의 차이분만 인덱싱.
- **배치 파이프라인**: ① changelog 잡(데이터소스별 차이분 → changelog 데이터셋, APPEND 트랜잭션) → ② merge changes 잡(changelog + 최근 사용자 편집을 기본 키로 병합) → ③ 하이드레이션 잡(병합 결과 → 인덱스 파일).
- **스트리밍 파이프라인**: 초~분 지연. "최신 업데이트 승리" — 순서 역전 이벤트가 오면 잘못된 데이터가 될 수 있음. 기본 **EXACTLY_ONCE**(정확히 1회 전달), 지연 절감용 AT_LEAST_ONCE 선택 가능.
- 업스트림 데이터셋의 스케줄이 자동 재인덱싱을 트리거 — 인덱싱 빈도가 온톨로지 컴퓨트 사용량의 주요 요인.

### OSv1(Phonograph) → OSv2
- OSv1은 레거시(저수준 DB 기능을 노출하는 큰 API 표면). **2026-06-30 이후 사용 불가** — 마이그레이션 필수. Ontology Manager에 통합 마이그레이션 프레임워크, **소크 기간**(최대 14일, OSv1 인덱스 병행 유지·재인덱싱 없이 롤백 가능) 제공. 온톨로지는 일부 타입만 OSv2여도 정상 동작.
- 주요 파괴적 변경: 편집은 **액션으로만**; writeback dataset → **materialization**(선택); 편집(액션) 이력은 Action Logs 외 미보존; 커스텀 애널라이저 미지원; OSv1의 1만 객체 API 한도가 OSv2에는 없음; OSv2는 스키마 마이그레이션 프레임워크 보유.

### 컴퓨트·볼륨 과금
- **쿼리 컴퓨트**: 컴퓨트-초 단위(쿼리당 최소 오버헤드 + 작업량 비례). 저장 리소스가 없는 API 쿼리는 대상 객체 타입(들)에 균등 귀속.
- **인덱싱 컴퓨트**: 인덱싱 빈도가 지배적; changelog 증분화로 절감.
- **온톨로지 볼륨**: 시간별 인덱스 크기(객체셋+링크) 측정, GB/GB-월.

## 12. 보안과 권한

- 현재 온톨로지 리소스는 **프로젝트 기반 권한 체계**(다른 Foundry 리소스와 동일)를 사용 — 프로젝트/폴더 수준에서 일괄 권한 관리. 구 "온톨로지 롤"·데이터소스 파생 권한 모델은 레거시(마이그레이션 도구 제공).
- 역할: Viewer(타입 열람; 객체를 보려면 백킹 데이터소스 접근 또는 보안 정책 통과 추가 필요) / Editor / Owner. Ontology Manager의 Security 탭에서 필요 권한 확인.
- **온톨로지 프로포절(Proposals)**: 메인 온톨로지 기준 **브랜치**에서 변경 후 리뷰·승인 → 병합. Pull Request에 비유. 리뷰어 초대, 리소스별/전체 승인·거부, In Progress → Approved, Global Branching 프로포절 병합으로 완료. My proposals / In review / Merged / Closed 탭.
- **행·열 수준 보안**:
  - **Granular policies**: 사용자 속성·컬럼(속성)·값을 비교하는 규칙+논리 연산자 집합 — RV와 객체 보안 정책의 기반.
  - **제한 뷰(RV)**: 데이터셋 수준 구성, 사용자가 볼 수 있는 행만 노출. Marking 컬럼(STRING ARRAY의 Marking ID) 기반 구성 가능. RV 백킹 객체 타입은 RV 정책의 권한을 상속. OSv2에서는 RV 자체를 볼 수 있어야 객체 열람 가능(OSv1은 마킹·행 정책만 충족하면 됨).
  - **객체 보안 정책(Object security policies)**: 백킹 데이터소스 권한과 **독립적으로** 객체 타입에 직접 행 수준 보안 구성. 속성 보안 정책과 결합하면 **셀 수준**(행×열) 권한.
  - **필수 통제 속성**: 속성값 기반 강제 접근 통제 — 같은 데이터소스의 다른 모든 속성을 보호. 종류: **Markings**(모든 마킹 보유 필요), **Organizations**(엄격한 사일로), **분류 마킹(CBAC)**(정부 데이터 계층 분류; 같은 통제 속성에서 다른 종류와 결합 불가).
  - **속성 보안 마킹**: 속성 수준 마킹 보호(Cipher text, 미디어 레퍼런스, 첨부, Geoshape, 타임시리즈, Vector 등에는 미지원).
- **온톨로지와 조직**: 온톨로지는 스페이스와 1:1 매핑(스페이스 생성 시 동일 조직 마킹의 온톨로지 자동 생성). 단일 조직 전용 또는 **공유 온톨로지**(공유 스페이스 생성 시 자동 생성; 여러 조직이 데이터·워크플로우를 안전하게 공유).

## 13. REST API와 OSDK

### REST API (API Gateway)
- 베이스: `/api/v2/ontologies/...`. 인증: Bearer 토큰, OAuth2 스코프 `api:ontologies-read` / `api:ontologies-write`.
- 주요 엔드포인트: List/Search Objects(중첩 3단계 쿼리 — lt/gt/lte/gte/eq, isNull, contains, and/or/not, orderBy, 페이지네이션), Aggregate Objects, Load Object Set(스냅샷 일관성 플래그), **Apply Action / Validate Action / Apply Action Batch**(20건; OSv2 전용·펑션 미호출 액션은 상향 가능, 배치는 알림 미지원), List Ontologies, Action Types, Query 실행.
- 페이지네이션: `nextPageToken`/`pageToken`, 토큰은 단명(즉시 순차 사용).

### OSDK (Ontology SDK)
- 자기 enrollment의 온톨로지에서 **생성되는 타입 지정 클라이언트 라이브러리** — "Foundry를 백엔드로". 고스케일 쿼리·라이트백·세밀한 거버넌스 활용.
- 언어: **TypeScript**(npm), **Python**(pip/conda, 3.9–3.12), **Java**(Maven, Java 17–21), 기타 언어는 OpenAPI 스펙으로 생성.
- 기능: 객체 조회(`fetchPage`, `where`, 링크 search around), 액션 적용(`applyAction`, `$validateOnly`/`$returnEdits`), 펑션·쿼리 호출(AIP Logic 펑션 포함), 첨부·집계.
- **Developer Console**에서 앱 생성: 포함할 객체/액션 타입 선택 → OAuth 클라이언트(ID/시크릿/리다이렉트) 발급. 앱 토큰은 **허가된 온톨로지 엔티티로 스코프 제한** + 사용자 권한과 교집합. 스코프: 제한형 앱은 `api:use-*`, 독립 클라이언트는 `api:*`.
- 배포: Developer Console **정적 웹 호스팅**(프론트엔드 전용, `@osdk/cli` 업로드), **Marketplace** 패키징.
- **Ontology MCP(OMCP)**: 앱의 온톨로지 리소스(객체 타입·액션 타입·쿼리 펑션)를 **Model Context Protocol 도구**로 노출 — 외부 AI 에이전트가 권한 범위 내에서 객체 읽기·액션 실행·쿼리 수행.

## 14. 온톨로지를 소비하는 애플리케이션

| 앱 | 역할 |
|---|---|
| **Object Explorer** | 온톨로지 검색·탐색: 키워드→속성 필터, 시각화(차트·맵), 객체셋 비교(Comparison Views), **벌크 액션**, Quiver로 열기/내보내기, 읽기 전용 SQL 분석 |
| **Workshop** | 위젯 기반 노/로우/프로코드 **운영 앱 빌더**(모듈). 객체 데이터 레이어에서 읽고, **액션으로 쓰고**, **펑션으로 로직** 수행. AIP Agent 위젯 포함 |
| **Quiver** | 객체+**타임시리즈** 분석·대시보드. 전용 고빈도 신호 처리 라이브러리와 타임시리즈 DB |
| **Vertex** | 디지털 트윈 그래프 시각화·**시나리오**(what-if 시뮬레이션: 액션+모델 입력 평가) |
| **Slate** | 완전 커스텀 HTML/CSS/JS 앱(객체+액션 통합, OSDK 사용 가능) |
| **Map** | 지리공간 분석(타임시리즈 오버레이, 링크 분석, 시뮬레이션) |
| **Notepad** | 객체 인식 협업 문서(타 앱 위젯·객체 임베딩) |
| **Pipeline Builder** | 파이프라인 출력을 **객체 타입으로 직접 배포**(이름·아이콘·속성 정의, 편집 활성화 — 배치 백킹만) |

## 15. AIP와 온톨로지

- **AIP Logic**: LLM 기반 펑션을 노코드로 제작·테스트·릴리스. Logic 펑션은 입력(객체·문자열 등)을 받아 값·객체·**온톨로지 편집**을 반환. 블록 조립식이며 핵심은 **Use LLM 블록**(프롬프트+도구+출력).
- LLM 도구 3종 (data/logic/action):
  - **Query objects**: LLM이 접근할 객체 타입·속성을 선언적으로 제한(토큰 효율), 필터·집계·링크 순회 지원.
  - **Apply actions**: 액션을 통해 온톨로지 편집(액션 검증·권한 적용).
  - **Call function**: 저장소 펑션·다른 Logic 펑션 호출.
- **AIP Agent(Chatbot) Studio**: 동일한 객체 조회 도구 + 검색 컨텍스트(retrieval context) 그라운딩.
- 코드 펑션 내 LLM 사용: 모델을 Resource Imports로 임포트 → 강타입 메서드(`createChatCompletion` 등) 생성. 임베딩으로 시맨틱 검색(Vector 속성). **Function interfaces**로 외부 LLM을 모델로 등록 가능.
- Automate 통합: Logic 파일에서 자동화 생성, 온톨로지 편집의 인간 검토 스테이징 지원.

## 16. 온톨로지 설계 모범 사례

**권장**:
- **데이터가 아니라 도메인에서 출발** — 도메인 이해 → 객체 모델 설계 → 소스 데이터를 그 모델로 매핑. "데이터를 보고 그 모양을 복제하지 말 것."
- 객체 타입 하나 = **실세계 엔티티 하나**(소스 시스템·부서별 표현이 아님).
- 모든 속성은 명확한 업무/기술 가치가 있어야 함.
- **자기설명적 이름**: `person.children` > `person.linkedChildPersonObjects`, `equipment.lastInspectionDate` > `equipment.dtLastInspMod`.
- 공통 특성은 넓고 희소한 타입 대신 **인터페이스**로 추상화. 확장 시 핵심 타입 vs 확장(링크된 새 타입, 인터페이스 구현, 속성 네임스페이스) 판단.
- 핵심 데이터 모델에 명확한 **보안 경계** — 확장이 접근 범위를 부지불식간에 넓히지 않도록.
- 로직 도구 선택: **사람/에이전트의 의사결정 → 액션**, **자동 변환 → 파이프라인**, 이벤트 구동 → 자동화, 사전 계산 가능한 연산 → 트랜스폼.

**안티패턴**:
- **Kitchen Sink**: 소스 시스템 스키마의 기벽을 그대로 반영한 온톨로지, 업무 무관 컬럼으로 어질러진 객체 타입.
- **도구 오용**: 파이프라인 일을 액션으로, 이벤트 구동 자동화 일을 파이프라인으로, 트랜스폼에서 미리 계산할 것을 펑션으로.
- **Time Machine**: 엔티티의 과거 버전을 별도 객체/타입으로 모델링(타임시리즈·스냅샷·버전 전략을 쓸 것).
- **중복**: "같은 것을 세 번 만들었으면 리팩터링" — 중복 객체 타입·중복 속성·복붙 워크플로우.

## 17. 주요 수치 제한 요약

| 항목 | 제한 |
|---|---|
| 객체 타입당 데이터소스 | 70개 (미디어셋·TS 싱크 제외) |
| 객체 수 (OSv2) | 무제한 (OSv1 API는 1만 한도) |
| 객체 타입당 속성 | 2,000개 |
| 인덱싱 처리량 | 객체 타입당 2 MB/s |
| 문자열 속성 크기 | ≤ 12 MB (초과 시 미디어 레퍼런스) |
| 배열 요소 | ≤ 100,000 (초과 시 링크 타입) |
| Struct | 깊이 1, 중첩 불가, 최소 1 필드 |
| API 이름 길이 | 1–100자 |
| 데이터소스:객체 타입 | 1:1 |
| searchable 인터페이스 구현 타입 | 50개 (non-searchable 1,000개) |
| 파생 속성 링크 순회 | 3단계 |
| 펑션 객체 로딩 | 10만 객체 (`.all()` 에러) |
| 펑션 집계 버킷 | 1만 개 |
| search-around | 검색당 3회 |
| 펑션 CPU / 경과 시간 | 30초(네트워크 60초) / 기본 60초 (Live Preview 280초) |
| 펑션 메모리 | 레거시 128MB, 서버리스 기본 1024MiB (512–5120 구성) |
| 펑션 동시 다운스트림 호출 | 10개 |
| TS v2 리소스 | 최대 8 vCPU / 5 GB |
| 액션 벌크 편집 | 기본 ~1만 객체 |
| 액션 배치 API | 20건 (배치 실행 구성 펑션 백드는 1만) |
| Writeback 웹훅 | 액션당 1개 |
| OSv1 지원 종료 | 2026-06-30 (소크 기간 최대 14일) |

## 18. 주요 문서 URL 인덱스

- 개요/개념: [Overview](https://www.palantir.com/docs/foundry/ontology/overview) · [Why Ontology](https://www.palantir.com/docs/foundry/ontology/why-ontology) · [Core Concepts](https://www.palantir.com/docs/foundry/ontology/core-concepts) · [Ontology System](https://www.palantir.com/docs/foundry/architecture-center/ontology-system) · [Best Practices](https://www.palantir.com/docs/foundry/ontology/ontology-best-practices)
- 객체/링크/속성: [Object types](https://www.palantir.com/docs/foundry/object-link-types/object-types-overview) · [Create object type](https://www.palantir.com/docs/foundry/object-link-types/create-object-type) · [Base types](https://www.palantir.com/docs/foundry/object-link-types/base-types) · [Properties](https://www.palantir.com/docs/foundry/object-link-types/properties-overview) · [Derived properties](https://www.palantir.com/docs/foundry/object-link-types/derived-properties) · [Structs](https://www.palantir.com/docs/foundry/object-link-types/structs-overview) · [Link types](https://www.palantir.com/docs/foundry/object-link-types/link-types-overview) · [Statuses](https://www.palantir.com/docs/foundry/object-link-types/metadata-statuses) · [Shared properties](https://www.palantir.com/docs/foundry/object-link-types/shared-property-overview) · [Value types](https://www.palantir.com/docs/foundry/object-link-types/value-types-overview)
- 인터페이스: [Overview](https://www.palantir.com/docs/foundry/interfaces/interface-overview) · [Create](https://www.palantir.com/docs/foundry/interfaces/create-interface) · [Implement](https://www.palantir.com/docs/foundry/interfaces/implement-interface) · [Extend](https://www.palantir.com/docs/foundry/interfaces/extend-interface)
- 액션: [Overview](https://www.palantir.com/docs/foundry/action-types/overview) · [Parameters](https://www.palantir.com/docs/foundry/action-types/parameter-overview) · [Rules](https://www.palantir.com/docs/foundry/action-types/rules) · [Submission criteria](https://www.palantir.com/docs/foundry/action-types/submission-criteria) · [Side effects](https://www.palantir.com/docs/foundry/action-types/side-effects-overview) · [Webhooks](https://www.palantir.com/docs/foundry/action-types/webhooks) · [Function-backed actions](https://www.palantir.com/docs/foundry/action-types/function-actions-overview) · [Action log](https://www.palantir.com/docs/foundry/action-types/action-log)
- 펑션: [Overview](https://www.palantir.com/docs/foundry/functions/overview) · [Functions on Objects](https://www.palantir.com/docs/foundry/functions/functions-on-objects) · [Object sets API](https://www.palantir.com/docs/foundry/functions/api-object-sets) · [Edits](https://www.palantir.com/docs/foundry/functions/edits-overview) · [Enforced limits](https://www.palantir.com/docs/foundry/functions/enforced-limits) · [Versioning](https://www.palantir.com/docs/foundry/functions/functions-versioning) · [Query functions](https://www.palantir.com/docs/foundry/functions/query-functions)
- 백엔드/편집: [Object backend](https://www.palantir.com/docs/foundry/object-backend/overview) · [Indexing](https://www.palantir.com/docs/foundry/object-indexing/overview) · [Data restrictions](https://www.palantir.com/docs/foundry/object-indexing/data-restrictions) · [OSv2 breaking changes](https://www.palantir.com/docs/foundry/object-backend/object-storage-v2-breaking-changes) · [OSv1→OSv2 migration](https://www.palantir.com/docs/foundry/object-backend/osv1-osv2-migration) · [How edits applied](https://www.palantir.com/docs/foundry/object-edits/how-edits-applied) · [Materializations](https://www.palantir.com/docs/foundry/object-edits/materializations)
- 보안: [Ontology permissions](https://www.palantir.com/docs/foundry/object-permissioning/ontology-permissions) · [Restricted views](https://www.palantir.com/docs/foundry/security/restricted-views) · [Object security policies](https://www.palantir.com/docs/foundry/object-permissioning/object-security-policies) · [Mandatory control properties](https://www.palantir.com/docs/foundry/object-link-types/mandatory-control-properties) · [Proposals](https://www.palantir.com/docs/foundry/ontologies/ontologies-proposals)
- API/OSDK/앱: [OSDK Overview](https://www.palantir.com/docs/foundry/ontology-sdk/overview) · [Developer Console](https://www.palantir.com/docs/foundry/developer-console/overview) · [API getting started](https://www.palantir.com/docs/foundry/api/general/overview/getting-started) · [Ontology MCP](https://www.palantir.com/docs/foundry/ontology-mcp/overview) · [Applications](https://www.palantir.com/docs/foundry/ontology/applications)
- AIP: [AIP Logic](https://www.palantir.com/docs/foundry/logic/overview) · [Logic blocks](https://www.palantir.com/docs/foundry/logic/blocks) · [Agent Studio tools](https://www.palantir.com/docs/foundry/agent-studio/tools)

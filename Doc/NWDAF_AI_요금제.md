# NWDAF AI 요금제 — 신규요금제 제안 (NWDAF 연동활용) 기능 설계

> **목적**: MyAI의 다섯 번째 기능 "신규요금제 제안 (NWDAF 연동활용)"의 설계 문서. 다음 세션에서 이 파일을 읽고 바로 개발·디버깅을 이어가기 위한 문서.
> 새 세션 시작 시: _"Doc/NWDAF_AI_요금제.md 읽고 이어서 개발해줘"_
>
> 작성: 2026-12-02 · 브랜치 `renewal_web_page` · 상태: **설계 + 화면 골격(목업)까지 완료, 백엔드 미개발**

---

## 1. 기능 개요

| 항목 | 내용 |
|---|---|
| 기능 제목 | **신규요금제 제안 (NWDAF 연동활용)** (내부 키: `plan`, 메뉴명: `신규요금제 제안`) — 2026-12-02 "맞춤형 요금제 분석"에서 변경 |
| 페이지 | `/demo_plan` → `app/static/demo_plan.html` |
| 한 줄 요약 | 기지국별 Data 과금 Packet을 Data Service ID 기준으로 누적한 사용량을 Local LLM이 분석해, 서비스 특화 **신규 요금제 기획안**을 만들어 준다 |
| 분석 축 | 기지국(Cell) · 지역 · Data Service ID · 사용자 연령대 (사용자 식별: MDN 또는 IMSI) |
| 실제 구조 | SKT **NWDAF** 장비가 수집한 Data를 분배받아 Agent가 실시간으로 사용량 DB를 갱신 → Local LLM이 주기적으로 분석 |
| 발표용(목업) 구조 | **[요금제 분석] 버튼** 클릭 시 위 값들을 **랜덤 생성해 DB에 저장** → Local LLM이 집계값을 분석해 신규 요금제 제안 |

### 1-1. 왜 필요한가 (발표 포인트)
- 요금제를 "전 가입자 평균"이 아니라 **지역 · 연령 · 서비스 사용 패턴** 단위로 쪼개서 기획할 수 있다.
- 분석은 **사내 Local LLM**에서 하므로 가입자 식별정보(MDN/IMSI)와 사용 패턴이 외부 Public AI로 나가지 않는다 (MyAI 플랫폼의 공통 강점).
- NWDAF 연동만 실제로 붙이면, 목업 단계의 "랜덤 생성"을 실시간 수집으로 바꾸는 것만으로 운영 구조가 된다.

---

## 2. 전체 흐름

### 2-1. 실제 운영 구조 (목표)
```
[SKT NWDAF] ──(사용량 이벤트: MDN/IMSI, Cell ID, Service ID, bytes)──▶ [수집 Agent]
                                                                         │ 분배·정규화
                                                                         ▼
                                                     [PostgreSQL: 사용량 원천 + 집계 테이블]
                                                                         │ 주기/요청 시 집계
                                                                         ▼
                                       [Local LLM (Ollama qwen3)] ── 신규 요금제 기획안 생성
                                                                         │
                                                                         ▼
                                                        [/demo_plan 화면 · 이력 DB 저장]
```

### 2-2. 발표용 목업 구조 (이번 개발 범위)
```
[요금제 분석 버튼]
   │ POST /plan_analysis/run  { sample_size, region_filter?, llm_model? }
   ▼
① 샘플 데이터 생성  — 기지국/지역/Service ID/연령대/MDN·IMSI 를 랜덤 생성 → DB INSERT
② 집계             — 지역×서비스, 연령대×서비스, 기지국 TOP N, 시간대(선택) 사용량 SUM/AVG
③ 프롬프트 구성     — 집계표(마크다운 표)만 LLM에 전달 (개별 가입자 row는 보내지 않음)
④ Local LLM 분석   — 세그먼트 인사이트 + 신규 요금제 2~3개 제안 (JSON 형식 요구)
⑤ 결과 저장/반환    — 분석 이력 테이블 저장 → 화면에 요약 지표 · 집계표 · 요금제 카드 표시
```

---

## 3. 데이터 설계 (초안 — 필드는 추후 확정)

> 사용자 요청: **DB 필드는 나중에 설계 예정.** 아래는 개발 착수용 **후보안**이며, 확정 시 이 섹션을 갱신한다.

### 3-1. 마스터성 값 (랜덤 생성 풀)
| 구분 | 예시 값 (목업) |
|---|---|
| 지역 | 서울 강남 · 서울 종로 · 경기 분당 · 부산 해운대 · 대구 수성 · 광주 상무 · 대전 둔산 · 제주 |
| 기지국 | 지역별 3~5개, `CELL-<지역코드>-<번호>` (예: `CELL-GN-001`) |
| Data Service ID | `SVC-VIDEO`(동영상) · `SVC-GAME`(게임) · `SVC-SNS` · `SVC-MUSIC` · `SVC-NAV`(내비) · `SVC-CLOUD` · `SVC-WEB` · `SVC-AI`(AI 서비스) |
| 연령대 | 10대 · 20대 · 30대 · 40대 · 50대 · 60대 이상 |
| 사용자 식별 | MDN `010-XXXX-XXXX` 또는 IMSI `450-05-XXXXXXXXXX` (목업은 **마스킹 저장** 권장: `010-****-1234`) |

### 3-2. 후보 테이블
**`plan_usage_records`** — 사용량 원천 (NWDAF 이벤트 1건 = 1 row, 목업은 랜덤 생성)
| 후보 필드 | 타입 | 비고 |
|---|---|---|
| id | bigserial PK | |
| batch_id | FK → plan_analysis_runs.id | 목업: 어느 버튼 실행에서 생성됐는지 |
| subscriber_key | varchar | MDN 또는 IMSI (마스킹/해시) |
| key_type | varchar | `MDN` / `IMSI` |
| age_group | varchar | `10s` ~ `60s+` |
| region | varchar | |
| cell_id | varchar | |
| service_id | varchar | |
| usage_bytes | bigint | 과금 Packet 누적 bytes |
| session_count | int | 선택 |
| hour_of_day | smallint | 선택 — 시간대 분석용 |
| collected_at | timestamptz | |

**`plan_analysis_runs`** — 분석 실행 이력 (Compare/MyTrip 이력 테이블과 같은 패턴)
| 후보 필드 | 타입 | 비고 |
|---|---|---|
| id | serial PK | |
| sample_size | int | 생성한 레코드 수 |
| aggregates_json | jsonb | ② 집계 결과 (화면 재표시용) |
| prompt_text | text | LLM에 보낸 프롬프트 (디버깅용) |
| llm_model | varchar | 예: `qwen3:14b` |
| proposal_json | jsonb | ④ LLM이 낸 요금제 제안 (파싱 성공 시) |
| proposal_raw | text | LLM 원문 (파싱 실패 대비) |
| status | varchar | `running` / `done` / `failed` |
| elapsed_ms | int | |
| created_at | timestamptz | |

> 실시간 NWDAF 구조로 갈 때는 원천 테이블이 매우 커지므로 **일/시간 단위 집계 테이블**(`plan_usage_daily` 등)을 따로 두는 것을 검토.

---

## 4. API 설계 (초안)

라우터 `app/api/plan_analysis.py` (`APIRouter(prefix="/plan_analysis", tags=["plan_analysis"])`), 기존 `travel_compare.py`와 같은 형태.

| Method | Path | 설명 |
|---|---|---|
| POST | `/plan_analysis/run` | 샘플 생성 → 집계 → LLM 분석 → 저장까지 한 번에 실행 |
| GET | `/plan_analysis/history?limit=30` | 분석 이력 목록 |
| GET | `/plan_analysis/history/{id}` | 이력 상세 (집계표 + 제안 + 프롬프트) |
| POST | `/plan_analysis/seed` | (선택) 데이터만 생성 — 디버깅용 |
| DELETE | `/plan_analysis/samples` | (선택) 목업 데이터 초기화 |

**`POST /plan_analysis/run` 요청**
```json
{ "sample_size": 2000, "regions": ["서울 강남", "부산 해운대"], "llm_model": "qwen3:14b" }
```
- `regions` 비우면 전체 지역. `llm_model` 비우면 서버 기본값.

**응답**
```json
{
  "run_id": 12,
  "summary": { "records": 2000, "subscribers": 640, "cells": 31, "total_gb": 1834.2 },
  "aggregates": {
    "by_service": [{ "service_id": "SVC-VIDEO", "gb": 712.4, "share": 0.39 }],
    "by_age_service": [{ "age_group": "20s", "service_id": "SVC-GAME", "gb": 120.3 }],
    "by_region_service": [{ "region": "서울 강남", "service_id": "SVC-VIDEO", "gb": 98.1 }],
    "top_cells": [{ "cell_id": "CELL-GN-003", "region": "서울 강남", "gb": 55.0 }]
  },
  "proposals": [
    {
      "name": "20대 게임 무제한 플러스",
      "target": "20대 · 게임/동영상 헤비 유저 · 수도권",
      "monthly_fee_krw": 49000,
      "data": "기본 50GB + 게임 서비스 데이터 무제한",
      "benefits": ["게임 트래픽 QoS 우선", "심야 동영상 2배"],
      "rationale": "20대 사용량의 41%가 SVC-GAME, 서울 강남·분당 기지국에 집중",
      "expected_effect": "해당 세그먼트 ARPU +8% 추정"
    }
  ],
  "insights": ["…"],
  "elapsed_ms": 18342
}
```

---

## 5. 백엔드 구성 (예정 파일)

| 파일 | 역할 |
|---|---|
| `app/models/plan_usage_record.py` | 3-2 원천 테이블 모델 |
| `app/models/plan_analysis_run.py` | 3-2 이력 테이블 모델 |
| `app/services/plan_sample_generator.py` | 랜덤 샘플 생성 (가중치로 그럴듯한 패턴 부여 — 아래 5-1) |
| `app/services/plan_analysis_service.py` | 집계(SQL GROUP BY) → 프롬프트 → Ollama 호출 → JSON 파싱 → 저장 |
| `app/api/plan_analysis.py` | 4장 API |
| `app/main.py` | `include_router(plan_analysis_router)` 추가, 모델 import (create_all 대상) — **`/demo_plan` 페이지 라우트는 이미 추가됨** |

- Ollama 호출은 `travel_compare_service.py`의 `_ollama()` 패턴을 그대로 사용 (`AIRequest` + `OllamaProvider().ask()`, `think=True`, `max_tokens=settings.OLLAMA_THINK_NUM_PREDICT`).
- 주의: `create_all()`은 **기존 테이블에 컬럼을 추가하지 않는다** (`app/main.py` 주석 참고). 테이블 필드를 바꾸면 마이그레이션/수동 ALTER 필요.

### 5-1. 샘플 생성 규칙 (발표에서 "의미 있는 결과"가 나오도록)
완전 균등 랜덤이면 LLM이 특징을 못 찾으므로 **세그먼트별 가중치**를 준다.
| 세그먼트 | 강조 패턴 |
|---|---|
| 10~20대 | SVC-GAME · SVC-SNS · SVC-VIDEO 비중↑, 심야 시간대↑ |
| 30~40대 | SVC-VIDEO · SVC-CLOUD · SVC-NAV, 출퇴근 시간대↑ |
| 50대 이상 | SVC-WEB · SVC-VIDEO(뉴스) 중심, 총사용량↓ |
| 지역 | 강남/분당 = 업무·클라우드↑, 해운대/제주 = 관광·내비·SNS↑ |
| 사용량 | 로그정규분포(소수 헤비 유저) 형태로 bytes 생성 |
- 실행마다 가중치에 약간의 노이즈를 줘서 **누를 때마다 결과가 조금씩 달라지게** 한다.

### 5-2. LLM 프롬프트 설계 (초안)
- System 성격: "통신사 요금제 기획 담당자. 주어진 집계표만 근거로 판단, 숫자 지어내지 말 것."
- 입력: 4장 `aggregates`를 **마크다운 표**로 변환한 텍스트 + 현재 기준 요금 가정(예: 5G 표준 69,000원/110GB 등 고정 상수).
- 출력 형식: **JSON만** 출력하도록 지시 → `{ "insights": [...], "proposals": [ {name, target, monthly_fee_krw, data, benefits, rationale, expected_effect} ] }`
- 파싱 실패 대비: 코드블록 제거 후 `json.loads` 재시도 → 실패 시 `proposal_raw` 원문을 화면에 그대로 표시.
- 개인정보: 프롬프트에는 **집계값만** 넣고 MDN/IMSI 개별 값은 넣지 않는다.

---

## 6. 화면 설계 (`/demo_plan`)

**현재 상태: 골격 완료** (`app/static/demo_plan.html`) — 공통 상단바(로고·타이틀 / 가운데 Home / 오른쪽 pill), 좌측 입력 패널 + 우측 결과 패널 레이아웃, 버튼 클릭 시 **화면 전용 목업 결과**가 표시됨 (백엔드 호출 없음).

```
┌ 상단바: [로고] 신규요금제 제안 (NWDAF 연동활용) [↩ Home]      [NWDAF 연동] [Local LLM 분석] [준비됨] ┐
├──────────────┬────────────────────────────────────────────────────────────────────┤
│ 분석 조건      │ 요약 지표: 레코드 수 · 가입자 수 · 기지국 수 · 총 사용량(GB)              │
│  샘플 규모     │ 서비스별 사용량 (가로 막대)                                           │
│  대상 지역     │ 연령대 × 서비스 TOP 표                                              │
│  분석 모델     │ 신규 요금제 제안 카드 2~3개 (이름 · 대상 · 월정액 · 데이터 · 혜택 · 근거)   │
│ [요금제 분석]   │                                                                  │
│ 분석 이력      │                                                                  │
└──────────────┴────────────────────────────────────────────────────────────────────┘
```
- 내일 할 일: JS의 `mockRun()`을 `fetch('/plan_analysis/run')` 호출로 교체하고 응답(4장 형식)을 그대로 렌더링.
- 진행 표시: "① 샘플 생성 → ② 집계 → ③ Local LLM 분석" 단계 표시 (LLM 응답이 10~30초 걸림).

### 6-1. 메인 홈(`/home`) 반영 — 완료
- 원형 링을 **4분할 → 5분할**로 변경 (기능 개수만큼 자동 분할하도록 코드 일반화).
- 배치(시계 방향): **신규요금제 제안(맨 위)** → DPI(우상) → MyTrip Agent(우하) → Compare(좌하) → MyAI(좌상).
- 칸 라벨: 제목 `신규요금제 제안` + 아래 작은 글씨 `(NWDAF 연동활용)` (`FEATURES`의 `sub` 필드).
- RoadMap 팝업 STEP 1: 이 기능은 `status: 'dev'` → **"개발 중"** 배지(핑크)로 표시. 개발 완료 시 `status` 제거하면 "완료"로 바뀜.
- 새 칸: 색상 `#f472b6`(핑크), 상단 메뉴에 `신규요금제 제안` 링크 추가.
- 롤오버 카드/상세 모달: 아직 Block Diagram·Call Flow 이미지가 없어 **"설계 중"** 안내로 표시. 이미지가 준비되면 `FEATURES`의 `net`/`flow`에 파일명만 넣으면 됨 (`app/static/images/net_plan.png`, `flow_plan.png`).

---

## 7. 내일 개발 순서 (체크리스트)

- [ ] DB 필드 확정 → 3-2 갱신
- [ ] 모델 2개 작성 + `main.py`에 import (create_all) — 서버에서 테이블 생성 확인 (`myaisql` → `\d plan_usage_records`)
- [ ] `plan_sample_generator.py` — 가중치 랜덤 생성, `/plan_analysis/seed`로 단독 검증
- [ ] 집계 SQL — 결과 JSON 형태 확인
- [ ] 프롬프트 + Ollama 호출 + JSON 파싱 (실패 대비 포함)
- [ ] `/plan_analysis/run`, `/history`, `/history/{id}` 라우터
- [ ] `demo_plan.html`의 `mockRun()` → 실제 API 연결, 이력 목록 연결
- [ ] (선택) Block Diagram / Call Flow 이미지 제작 → 홈 카드·모달 반영
- [ ] 서버(192.168.10.86) 배포 → `myaiRe`

## 8. 디버깅 포인트 / 미결 사항

| 구분 | 내용 |
|---|---|
| LLM 응답 시간 | qwen3:14b + think 사용 시 수십 초 → 화면 진행 표시 필수, 필요 시 qwen3:8b |
| JSON 깨짐 | qwen3가 `<think>`/코드블록을 섞어 낼 수 있음 → 제거 후 파싱, 실패 시 원문 표시 |
| 숫자 환각 | "집계표에 없는 숫자 금지" 지시 + 근거(rationale)에 집계표 수치 인용 요구 |
| 데이터 누적 | 버튼 누를 때마다 쌓이므로 "이번 실행분만 분석" vs "누적 분석" 정책 결정 필요 (`batch_id`로 구분 가능) |
| 개인정보 | 목업이라도 MDN/IMSI는 마스킹 또는 해시 저장 권장 |
| 미결 | DB 필드 확정, 요금 기준값(기존 요금제 표) 정의, 이력 화면 범위, NWDAF 실연동 인터페이스(추후) |

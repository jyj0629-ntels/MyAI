# RenewWEB — 메인 페이지(/home) 리뉴얼 작업 인수인계 문서

> **목적**: 새 Claude 세션을 열었을 때 이 파일 하나만 읽으면 지금까지의 소스·개발 내용·결정 사항·작업 방식을 모두 이어받을 수 있게 정리한 문서.
> 새 세션 시작 시: _"Doc/RenewWEB.md 읽고 이어서 작업해줘"_ 라고 요청하면 됨.
>
> 최종 갱신: 2026-12-01 · 브랜치 `renewal_web_page` · 기준 커밋 `0557730` (이후 이 문서 커밋 추가)

---

## 1. 프로젝트 한눈에 보기

| 항목 | 내용 |
|---|---|
| 프로젝트 | **MyAI** — Local LLM(Ollama) 기반 개인화 멀티 AI Agent 플랫폼 (엔텔스 사내 PoC) |
| 저장소 | `https://github.com/jyj0629-ntels/MyAI.git` (origin) |
| 작업 브랜치 | `renewal_web_page` (원격 push 완료) · 메인 브랜치 `main` |
| 백엔드 | FastAPI (`app/main.py`), PostgreSQL + pgvector, Ollama(qwen3), n8n — `docker-compose.yml` (myai-api:8000, postgres:5432, ollama:11434, n8n:5678) |
| 실행 | 컨테이너 `uvicorn app.main:app --host 0.0.0.0 --port 8000`. 로컬에선 이미 8000 포트에서 서버가 떠 있었음 (`/home`은 디스크의 html을 매 요청 읽으므로 **파일만 고치면 재시작 없이 반영**, 브라우저는 Ctrl+F5) |
| 리뉴얼 범위 | **`app/static/home.html` 한 파일**(약 1,190줄, HTML+CSS+JS 단일 파일, 외부 라이브러리 없음) + `Doc/*.md` |

### 1-1. 페이지 라우트 (`app/main.py`)
| URL | 파일 | 기능 |
|---|---|---|
| `/home` | `app/static/home.html` | **리뉴얼한 메인 페이지 (이번 작업 대상)** |
| `/demo`, `/ui` | `app/static/index.html` | MyAI (개인화 멀티 AI 비서) — `/ai/chat`, `/conversations/?feature=myai`, `/memory-items/user/{id}` |
| `/demo_dpi` | `app/static/demo_dpi.html` | DPI (로컬 LLM 프롬프트 재작성 + 금지어) — `/ai_dpi/chat`, `/forbidden-terms/` |
| `/demo_compare` | `app/static/demo_compare.html` | Compare (Public AI 응답 수집·교차검증) — `/compare/run`, `/compare/history` |
| `/demo_travel` | `app/static/demo_travel.html` | MyTrip Agent (2단계 질의 여행 Agent) — `/travel_compare/run`, `/travel_compare/history` |
| `/ai/providers/status`, `/health`, `/health/db` | main.py | 상태 확인 |

백엔드 주요 폴더: `app/api/`(ai, ai_dpi, compare, conversations, forbidden_terms, memory, memory_item, markdown_memory, response_format_templates, travel_compare, users), `app/services/`(chat_orchestrator, local_brain, dpi_rewrite, compare, travel_compare, memory_* 파이프라인 등), `app/ai/`(providers, models, services). **이번 리뉴얼에서 백엔드는 수정하지 않음.**

### 1-2. 정적 이미지 (`app/static/images/`, PPT에서 생성)
- `net_{myai,dpi,compare,travel}.png` — 연동망 구성도(Block Diagram), 약 1172×816
- `flow_{myai,dpi,compare,travel}.png` — 기능 순서도(Call Flow), 약 1800×864
- 캐시 버스팅: `IMG_V = '?v=20261130'`
- 원본 PPT: `BlockDiagram_PPT/MyAI_Block_Diagram(CallFlow).pptx`, `BlockDiagram_PPT/MyAI_LocalLLM_Agent_Proposal_Draft.pptx` (※ Proposal_Draft.pptx는 사용자가 수정한 상태로 **미커밋** — 사용자 확인 전 커밋 금지)

### 1-3. Doc 폴더 MD 파일
| 파일 | 내용 요약 |
|---|---|
| `Doc/RenewWEB.md` | **이 문서** (리뉴얼 인수인계) |
| `Doc/AI_Agent_RoadMap.md` | /home RoadMap 팝업 문구 원문 (개발 완료 4개, 통신사 TOP5, Phase 0~3). **사용자가 회사 노트북에서 수정 후 수정 항목을 알려줄 예정 → 받으면 home.html의 `TOP5`/`PHASES`/소개 문구에 반영하고 md도 동기화** |
| `Doc/CallFlow_Review.md` | MyAI 기능별 Call Flow 리뷰 (Step 1 초기화 → 2 질문 전송 → 3 서버 처리·선호도·메모리 → 4 Local Brain 프롬프트 → 5 멀티 Provider fanout·비교 → 6 응답 반환 → 7 대화 기록 저장) |
| `Doc/Kiro_Review.md` | 소스 리뷰 결과 Action Items (필수: Step6 통신사 하드코딩 문장 제거, Consensus 점수 LLM 판정값화, Ollama num_predict 복구, 선호도 빈도 임계값 연결, 테마 분류 LLM화 / 권장: 하드코딩 숫자 Config화, 미사용 코드 정리, fallback 문구 최소화 / 로드맵: provider별 프롬프트 차등) |

---

## 2. /home 화면 구성 (현재 최종 상태)

```
┌ Top bar ─────────────────────────────────────────────────────────────┐
│ [AAI] SKT AAI  (hover → "SKT Advanced AI")     MyAI DPI Compare MyTrip │
└───────────────────────────────────────────────────────────────────────┘
┌ SKT ──────────────────────────────┐  ┌ Public AI ─────────────────────┐
│ ☁ SKT 유휴서버 활용 및 GPU, 인프라,  │  │ 🌐 Public AI (Copilot, Claude,   │
│        학습 Data 투자               │  │        ChatGPT and so on)       │
└──────────────┬────────────────────┘  └───────────────┬───────────────┘
               │ 연동 (28px, 빛 점 상하 이동)              │ 연동
┌ 엔텔스 삼환빌딩 영역 (.building) ────────────────────────────────────────┐
│ 🏢 엔텔스 삼환빌딩(AI DATA센터 구축) [RoadMap›]   [수익표›] 엔텔스 투자 및 수익표(RoadMap) 📈 │
│ 1) 서버실 확장 및 보안 안정성, 연 서버 및       연간 유지보수 안정수익 ●            │
│    AI Agent 유지 보수 투자                      AI Agent 기능 개발 수익 ●           │
│ 2) 신규 Agent 기능 개발 투자                    AI 연동 신규 기능 및 Legacy 연동 개발 ● │
│                    ╭─────────┬─────────╮                                │
│                    │  MyAI   │   DPI   │  ← 4분할 원 (ring)               │
│                    │   [SKT 유휴서버+GPU]│     가운데 = LOCAL AI CORE      │
│                    │ Compare │ MyTrip  │                                │
│                    ╰─────────┴─────────╯                                │
└───────────────────────────────────────────────────────────────────────┘
 하단 hint: 마우스 올리면 설명 / 클릭하면 기능 화면 / 가운데=플랫폼 구성 / 삼환빌딩=RoadMap
```

### 2-1. 동작 명세 (사용자가 확정한 값)
| 요소 | 동작 |
|---|---|
| 원 4분할 배치 | 좌상 **MyAI**(-135°), 우상 **DPI**(-45°), 우하 **MyTrip Agent**(45°), 좌하 **Compare**(135°) |
| Roll Over | **1초(`SHOW_DELAY=1000`) 뒤** 팝업. 대기 중 `.seg.pending` 으로 칸이 1초간 서서히 차오름(진행 표시). 1초 전에 빠지면 취소 |
| Roll Out | **0.5초(`HIDE_DELAY=500`) 뒤** 닫힘. 그 사이 팝업/칸으로 돌아오면 유지 |
| 열린 칸 효과 | 바깥으로 30px 이동 + scale(1.06) 튕김, 흰 테두리 5px, 진한 색(fill .34, 시작시 flash .9), 이중 drop-shadow 글로우, 빛 스윕(SMIL gradient), 중심에서 퍼지는 에너지 파동 2겹, 다른 칸은 어둡게. 라벨 1.3배 + 아이콘 bob 애니메이션 + 텍스트 글로우 |
| 롤오버 카드(팝업) | **반대쪽 절반에 도킹** (좌측 칸 → 오른쪽, 우측 칸 → 왼쪽). 폭 `min(50%+16px, 800px)` → 원 중심까지 덮음(가운데 서버/GPU 가려도 OK라고 사용자 확인). 내용: 아이콘·제목·태그, brief 설명, Block Diagram(net_*.png), [상세 설명] [기능 열기 →] |
| 칸 클릭 | "warp" 전환: 클릭 지점에서 기능 색이 원형으로 화면 전체 확장 + 아이콘/제목/LOADING → 850ms 후 해당 페이지 이동 (`launch()`) |
| [상세 설명] 팝업 | 설명, 동작 흐름(ol), 핵심 포인트(ul), **연동망 구성도 → 기능 순서도를 세로로 1장씩 전체 폭**, 하단 [닫기][기능 열기] **sticky 고정** + 팝업 내부 스크롤(overscroll contain). 폭 1120px |
| 가운데 원 클릭 | CORE 플랫폼 설명 팝업 (`openModal(CORE)`) |
| 삼환빌딩 헤더 클릭 | **AI Agent RoadMap 팝업** (`openRoadmap()`, 폭 1180px) |
| 수익표 패널 클릭 | **투자 및 수익표 팝업** (`openRevenue()`) |
| 상단 로고 hover | "AAI" → "Advanced AI" 로 슬라이드 교체, 아이콘 회전·글로우 |
| ESC / 바깥 클릭 | 팝업 닫기 |
| 터치 기기 | 첫 탭 = 카드 미리보기(하단 시트), 두 번째 탭 = 이동 |
| 좁은 화면 | building 컨테이너 ≤1000px → 카드가 하단 bottom-sheet, 헤더·수익표 패널은 static 배치. ≤700px → 상단 SKT/Public AI 박스 축소 |
| 접근성 | 칸/코어/헤더/패널 모두 tabindex+role, Enter/Space 동작, `prefers-reduced-motion` 시 애니메이션 off |

### 2-2. 크기 규칙
- 원 지름 `--ring: clamp(440px, min(100cqw - 80px, 100vh - 140px), 960px)` (cqw = building 컨테이너 폭) → 화면을 꽉 채움
- 삼환빌딩 제목은 **좌상단 absolute**, 수익표 패널은 **우상단 absolute** (원이 세로 공간을 최대로 쓰게 하기 위함 — 사용자 요구)
- SVG viewBox 800×800, `C=400, R_OUT=384, R_IN=170, R_CORE=152, GAP=3°`

---

## 3. home.html 코드 구조 (식별자 기준, 줄번호는 변동 가능)

### 3-1. CSS 섹션 (`<style>` 내 주석 순서)
`:root` 토큰(--bg #070e1b, --primary #6ee7f9, --primary-2 #9a7bff, --text, --muted …) → Top bar(`.brand`, `.brand-mark`, `.aai .short/.long`) → Scene(`.scene` grid, `.building` = container `bld`, `.bld-head`, `.rm-pill`, `.bld-sub`, `.bld-svc`(번호 목록 counter)) → `.stage`/`.ring-box`(container `ring`) → Segments(`.seg`, `.hi`, `.edge`, `.wave`, `.seg.on`, `.seg.pending`, `.spin`, `.pulse`) → Labels(`.label .icon/.t/.s`, `.label.on`) → Core(`.core-label`, `.led`, `.gpu-glow`) → Rollover cards(`.pcard`, `.dock-l/.dock-r`, `.pc-*`) → 투자 및 수익표 panel(`.rev`, `.rev-list`, `.rev-icon`) → `@container bld (max-width:1000px)` → Link(`.link .track/.pkt/.cap`, 세로 toD/toU) → SKT/Public AI(`.skt`, `.skt.pai`, `.top-row`, `.top-col`) → `.hint` → Detail modal(`.modal`, `.modal.wide`, `.m-head/.m-desc/.m-cols/.m-box/.m-imgs/.m-actions(sticky)`, `.btn`) → 투자 및 수익표 popup(`.inv-row/.inv`, `.rv-wrap/.rv-table`) → RoadMap popup(`.rm-sec`, `.done-row/.done`, `.top5/.idea/.rank/.grid3/.cell/.tags`, `.phases/.phase`, `.rm-note`) → Warp(`.warp`, `.w-*`) → reduced-motion

### 3-2. HTML 골격
`canvas#net`(배경 네트워크 파티클) → `.topbar`(brand + menu 링크 4개) → `main > .scene` [ `.top-row` [ `.top-col`(aside.skt + .link) , `.top-col`(aside.skt.pai + .link) ] , `section.building` [ `header.bld-head#bldHead` , `aside.rev#revPanel`(ul#revList는 JS로 채움) , `.stage#stage > .ring-box#ringBox > svg#ring` ] ] → `.hint` → `.modal-bg#modalBg > .modal#modal` → `.warp#warp`

### 3-3. JS 데이터 (수정 시 여기만 고치면 화면 반영)
| 상수 | 용도 / 필드 |
|---|---|
| `ICONS` | 인라인 SVG 아이콘: `core, myai, dpi, compare, travel` |
| `CORE_VIS` | 가운데 서버랙(깜빡이는 LED) + 회전 동기화 화살표 + 빨간 `+` + GPU 칩 SVG |
| `FEATURES[4]` | `key,title,color,href,angle,pos(tl/tr/br/bl),tag,summary(원 안 2줄),brief(카드),desc,steps[],points[],net,flow` — 색: MyAI #6ee7f9, DPI #a78bfa, MyTrip #fbbf24, Compare #6ee7b7 |
| `CORE` | 가운데 플랫폼 팝업 (desc: "SKT의 유휴 서버 자원에 GPU를 탑재하고, 엔텔스 삼환빌딩(AI DATA센터)에서…") |
| `TOP10[10]` | RoadMap 코어망 특화 Agent: `title,color,base,one,feats[],why,effect,conv(타 산업 사례 접목),nf(연동 NF·신규 장비),tags[]` |
| `EQUIP[6]` | RoadMap STEP 3 신규 개발 제안 연동 장비·모듈: `n,d,r(관련 항목),k(color)` |
| `PHASES[4]` | `t,h,c,items[]` (Phase 0 완료 ~ 3 장기) |
| `REVENUE[4]` | 수익표: `name,sub,kind,k(color),detail,model,phase,amount('' → "입력 예정")`. 앞 3개가 우상단 패널 목록에 표시 |
| `INVEST[2]` | SKT 투자(유휴서버 활용, GPU, 인프라, 학습 Data) / 엔텔스 투자(서버실 확장 및 보안 안정성, 연 서버 및 AI Agent 유지 보수, 신규 Agent 기능 개발) |
| `SHOW_DELAY=1000`, `HIDE_DELAY=500` | 롤오버/롤아웃 지연 |

### 3-4. JS 함수
`sector()`(도넛 조각 path) · ring 빌드(defs: 기능별 radialGradient `g-*`, 빛 스윕 `sh-*`(animateTransform, beginElement로 재생), clipPath `cl-*`) · `scheduleShow/cancelShow/show/setOff/hide/scheduleHide` · 카드 생성(`cards`) · `launch(f,x,y)`(warp, pageshow 시 복구) · `openModal(f)`/`closeModal()` · `openRoadmap()` · `openRevenue()` · 배경 파티클 IIFE

---

## 4. 요청 → 반영 이력 (시간순, 사용자 결정 사항 포함)

1. 기존 /home(기능별 카드 + PPT 이미지 나열) → **원형 허브**: 가운데 SKT 유휴서버+GPU(Local LLM & Agent), 바깥 원 기능별 균등 분할, 클릭 시 상세 팝업
2. 사용자 스케치 반영: 4분할(MyAI/DPI/Compare/MyTrip), 바깥 프레임 '엔텔스 빌딩' + SKT 연결, **Roll Over 팝업(설명+Block Diagram), 클릭 = 기능 페이지 이동**, 영상미 있는 애니메이션
3. SKT를 아래로(→ 이후 다시 위로), 원을 최대 크기로, 빌딩 제목은 **왼쪽 상단**
4. 로고 "MyAI Platform" → **"SKT AAI"**, hover 시 **"Advanced AI"**. 롤오버 효과 더 강렬하게(진한 색, 큰 폰트/아이콘). 팝업 더 크게(가운데 가려도 OK) → 카드를 **반대쪽 절반에 도킹**하는 방식으로 결정
5. SKT 박스 **상단 배치**, 문구 한 줄. 빌딩 제목 클릭 → **RoadMap 팝업 + 통신사용 Local LLM Agent TOP5 검토** (통신사 한정, 간략 설명 포함)
6. [상세 설명] 팝업: 두 다이어그램 **세로 1장씩 크게**, 닫기/기능열기 버튼 항상 클릭 가능(sticky + 스크롤)
7. 빌딩명 "금하빌딩" → **"엔텔스 삼환빌딩(AI DATA센터 구축)"** (관련 문구 전부)
8. SKT 문구 → **"유휴서버 활용 및 GPU, 인프라, 학습 Data 투자"**
9. 빌딩 부제 → 서비스 제공 항목 목록: **1) 서버실 확장 및 보안 안정성, 연 서버 및 AI Agent 유지 보수 투자 / 2) 신규 Agent 기능 개발 투자** ("연 서버"는 사용자 원문 그대로 — "연간"인지 미확인)
10. Roll Over 2초/Roll Out 1초 → 체감 느림 → **1초 / 0.5초**로 확정. 연동 간격 축소(28px). 우상단 **"엔텔스 투자 및 수익표(RoadMap)"** 패널 + 표 팝업
11. 상단을 **SKT(좌) + Public AI (Copilot, Claude, ChatGPT and so on)(우)** 두 박스로, 각각 연동 선
12. RoadMap 팝업 문구를 `Doc/AI_Agent_RoadMap.md`로 추출 (회사 노트북에서 수정 예정)
13. 커밋·push: `0557730` → `renewal_web_page`

### 4-1. RoadMap TOP10 (2026-12-02 개정) — 검토 주체: SKT Core Network 팀(PCF·NWDAF·HSS·NAG 등)
- 기존 TOP5의 4번(스미싱·스팸·보이스피싱), 5번(요금제 추천·해지방어) 제외 → 코어망 운용 효율·안정성 중심 TOP10으로 재선정
- 선정 기준: 운용 효율·안정성 기여 × 데이터 외부 반출 제약 × 타 산업 검증 사례 × 기존 PoC 연계성
1. 코어망 장애 RCA·복구 가이드 Agent  2. 코어 장비 지식베이스 RAG  3. MOP 자동 생성·변경 리스크 검토  4. PCF 정책·NF 설정 사전 검증  5. NWDAF 자연어 망 분석
6. 시그널링 폭주 예측·용량 계획  7. 코어 시그널링 보안 위협 탐지  8. HSS·UDM 가입자 데이터 정합성 감사  9. 사내 생성형 AI 보안 Gateway(개발·운용자용)  10. VoC ↔ 코어망 품질 연계
- 팝업 구성: STEP 1 완료·진행 / STEP 2 TOP10(+공통 원칙: LLM은 분석·제안, 반영은 승인+OSS) / STEP 3 신규 연동 장비·모듈 / STEP 4 Phase 0~3
- 상세 문구·참고 출처는 `Doc/AI_Agent_RoadMap.md` 참고. 정량 효과 수치는 넣지 않음(PoC 검증 필요 주석)

### 4-2. 투자 및 수익표 (현재 내용)
| No | 수익 항목 | 수익 모델 | 성격 | 시기 | 금액 |
|---|---|---|---|---|---|
| 1 | 연간 유지보수 안정수익 | 연간 유지보수 계약(월·연 정액) | 안정·반복 | Phase 0~상시 | 입력 예정 |
| 2 | AI Agent 기능 개발 수익 | 과제별 개발 용역 + 사용량/라이선스 | 프로젝트 | Phase 1~3 | 입력 예정 |
| 3 | AI 연동 신규 기능 및 Legacy 연동 개발 | 연동 개발 용역 + 연동 유지보수 | 프로젝트+반복 | Phase 1~ | 입력 예정 |
| 4 | 학습 Data 구축·LLM 튜닝 지원 (**추가 검토 항목, Claude 제안**) | 데이터 구축·튜닝 용역 | 프로젝트 | Phase 2~ | 입력 예정 |
- 금액·합계는 **임의로 만들지 말 것** (사용자가 사업안 확정 후 입력). 주요 내용/수익 모델/시기 문구는 Claude 초안

---

## 5. 작업 방식 · 환경 메모 (새 세션 필독)

- **사용자 선호**: 한국어로 소통. 수정 후 **Chrome에서 바로 확인 가능하게 띄워주기**를 매번 원함 → PowerShell:
  `Start-Process "C:\Program Files\Google\Chrome\Application\chrome.exe" -ArgumentList "--new-window","http://localhost:8000/home"` (Git Bash 백그라운드 실행은 창이 안 뜰 수 있음). 안내 시 **Ctrl+F5** 새로고침 언급
- 사용자는 화면 캡처 이미지 + "[수정사항] 수정1) 수정2)…" 형식으로 요청함. 원문 문구는 그대로 반영
- **집 노트북엔 Python 없음** (WindowsApps 스텁만 있음) → 일괄 치환은 `sed` 또는 Edit 도구 사용
- **검증 방법(헤드리스 Chrome 스크린샷)**:
  - 기본: `chrome.exe --headless=new --disable-gpu --hide-scrollbars --window-size=1600,950 --virtual-time-budget=3000 --screenshot=<scratchpad>/x.png http://localhost:8000/home`
  - hover/팝업 확인: `app/static/_hovertest.html`(같은 origin iframe으로 `/home` 로드 후 `dispatchEvent(new MouseEvent('mouseenter'))`, `.pc-more` click, `#bldHead`/`#revPanel` click, 필요시 `*{transition:none!important}` 주입) 임시 생성 → 스크린샷 → **반드시 삭제**
  - `file://`로 열면 `/static/...` 이미지가 깨지므로 서버 URL로 확인
- 커밋/푸시는 사용자 요청 시에만. 커밋 메시지 끝에 `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`
- 다른 사람 작업물(예: `MyAI_LocalLLM_Agent_Proposal_Draft.pptx`)은 사용자 확인 없이 커밋하지 않음

---

## 6. 남은 일 / 대기 중

- [ ] 사용자가 `Doc/AI_Agent_RoadMap.md` 수정본 전달 예정 → `TOP5`, `PHASES`, RoadMap 소개 문구 반영 + md 동기화
- [ ] 투자 및 수익표: 금액·합계 입력, 4번 항목(학습 Data) 유지 여부 확인, 문구 확정 (원하면 수익표도 md로 추출)
- [ ] "연 서버" 표현 확인 ("연간 서버"인지)
- [ ] Public AI 박스 클릭 동작(현재 없음) 필요 여부
- [ ] `BlockDiagram_PPT/MyAI_LocalLLM_Agent_Proposal_Draft.pptx` 커밋 여부 사용자 확인
- (참고) 백엔드 개선 과제는 `Doc/Kiro_Review.md` Action Items

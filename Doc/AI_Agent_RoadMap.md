# 엔텔스 AI Agent RoadMap

> 부제: SKT 유휴서버 + GPU 기반 Local LLM · AI Agent 개발 계획
>
> (메인 페이지 `/home` 의 "엔텔스 삼환빌딩 (AI DATA센터 구축)" 클릭 시 표시되는 팝업 문구 원문)
>
> 개정: 2026-12-02 — 검토 주체(SKT Core Network 팀: PCF · NWDAF · HSS · NAG 등 표준 장비 설계/개발/운용 부서)에 맞춰 TOP 5 → **코어망 특화 TOP 10**으로 재선정. 기존 4번(스미싱·스팸·보이스피싱 탐지), 5번(맞춤 요금제 추천·해지방어)은 제외.

엔텔스는 삼환빌딩 AI DATA센터에서 SKT 유휴서버 유지보수와 함께 Local LLM 기반 AI Agent를 개발합니다.
아래는 이미 구현한 기능과, **코어망 장비(PCF · NWDAF · HSS · NAG 등)의 설정 · 로그 · 시그널링 · 가입자 데이터처럼 외부로 내보낼 수 없는 데이터를 사내 서버의 Local LLM(MyAI)으로 처리해 운용 효율과 안정성을 높이는 업무**를 기준으로 선정한 다음 개발 후보 TOP 10입니다.
각 항목은 타 산업의 Local LLM 활용 사례를 코어망에 접목(Convergence)한 것으로, 신규 서비스와 함께 **새로 개발할 연동 장비 · 모듈**을 함께 제안합니다.

---

## STEP 1. 개발 완료 · 진행 항목

_PoC 구현 · 시연 가능 / 신규 기능 개발 중_

| 기능 | 설명 | 상태 |
|---|---|---|
| MyAI | 개인화 멀티 AI 비서 | 완료 |
| DPI | 로컬 LLM 프롬프트 재작성 | 완료 |
| MyTrip Agent | 개인 성향 반영 여행 Agent | 완료 |
| Compare | Public AI 응답 수집 · 교차검증 | 완료 |
| 신규요금제 제안 | NWDAF 연동 데이터 기반 요금제 기획 | 개발 중 |

---

## STEP 2. 코어망 특화 Local LLM Agent TOP 10

_선정 기준: 코어망 운용 효율 · 안정성 기여 × 데이터 외부 반출 제약 × 타 산업 검증 사례 × 기존 PoC 연계성_

**공통 원칙 — LLM은 "분석 · 제안", 실행은 "사람 승인 + 기존 OSS"**
LLM이 망 장비를 직접 제어하지 않습니다. 분석 결과와 조치안 · 설정안을 만들고, 운용자 승인과 기존 OSS/EMS 절차를 거쳐서만 반영합니다. (에너지 · 발전 분야 Local LLM 도입 가이드의 "LLM은 데이터 처리기이지 설비 제어기가 아니다" 원칙을 그대로 적용)

### 1. 코어망 장애 RCA · 복구 가이드 Agent (Core NOC Copilot)

PCF · NWDAF · HSS · NAG · AMF/SMF 등 코어 NF의 알람 · 로그 · KPI를 Local LLM이 묶어 근본 원인(RCA)을 추정하고, 과거 장애 이력 · 운용 매뉴얼을 근거로 조치 가이드와 장애 보고서 · 교대 인수인계서를 자동 작성합니다.

- **주요 기능**
  - 알람 폭주 시 NF 간 연관 알람 그룹핑 · 우선순위화
  - 근본 원인 추정 + 유사 과거 장애 검색, 조치 Runbook 추천
  - 장애 티켓 · 보고서 · 야간 교대 인수인계서 자동 작성
- **왜 Local LLM인가**: 망 구성 · 장비 설정 · 장애 로그는 외부 반출이 불가한 기간통신망 핵심 정보
- **기대 효과**: 장애 복구 시간(MTTR) 단축, 야간 · 주말 운용 부담 감소, 숙련자 노하우의 시스템화
- **타 산업 사례 → 접목**: 제조 공장의 온프레미스 Plant Copilot(알람 이력 · 운전 로그로 교대 보고서 자동 생성, 설비 로그 해석)을 코어 NOC에 적용
- **연동 NF · 신규 장비**: 각 NF Syslog / Fault(FM) · Performance(PM) 수집 → **Core AIOps 수집 어댑터** 신규 개발 (기존 OSS/EMS 병행)
- **기반**: Compare · MyTrip Agent(다단계 추론) 확장
- **태그**: 망 운용(NOC), AIOps, RCA

### 2. 코어 장비 지식베이스 RAG Copilot

3GPP 규격, 벤더 장비 매뉴얼, 사내 설계서 · 운용 지침, 과거 장애 · 작업 이력을 사내 지식베이스로 만들어, 설계 · 개발 · 운용 담당자가 자연어로 묻고 근거 문서와 함께 답을 받습니다.

- **주요 기능**
  - 3GPP(TS 23/29 계열) · 벤더 매뉴얼 · 사내 문서 통합 검색 (근거 출처 표시)
  - "이 Cause Code 의미 / 이 파라미터 영향 범위" 같은 운용 질의응답
  - 신규 입사자 · 타 부서 인력 온보딩 학습 도우미
- **왜 Local LLM인가**: 사내 설계서 · 망 구성도 · 벤더 비공개 문서는 외부 AI에 업로드할 수 없음
- **기대 효과**: 문서 탐색 시간 단축, 숙련자 의존도 완화, 부서 간 지식 공유
- **타 산업 사례 → 접목**: GSMA Foundry의 TelecomGPT · Open Telco Knowledge Graph(3GPP 문서 기반), 제조 · 발전소의 정비 매뉴얼 RAG를 사내 전용으로 구축
- **연동 NF · 신규 장비**: 문서 저장소 · 위키 · 장애 티켓 시스템 연동 → **사내 Telco 지식 그래프 서버**
- **기반**: MyAI(RAG) 확장 · 가장 빠른 PoC
- **태그**: RAG, 지식관리, 3GPP

### 3. MOP(작업절차서) 자동 생성 · 변경 리스크 검토 Agent

장비 증설 · SW 업그레이드 · 설정 변경 작업 시, 작업 요청과 현재 구성 정보를 바탕으로 MOP 초안 · 사전 점검 항목 · 롤백 절차를 생성하고, 과거 작업 장애 이력과 비교해 위험 요소를 검토합니다.

- **주요 기능**
  - 작업 유형별 MOP 초안 · 사전/사후 점검 체크리스트 · 롤백 절차 자동 작성
  - 과거 작업 장애 이력 기반 위험 구간 경고 (영향 NF · 가입자 범위)
  - 작업 결과 로그 자동 비교 · 완료 보고서 생성
- **왜 Local LLM인가**: MOP에는 장비 IP · 계정 · 망 구성 등 보안 등급 정보가 포함됨
- **기대 효과**: 작업 준비 시간 단축, 휴먼 에러로 인한 작업 장애 예방, 변경관리 표준화
- **타 산업 사례 → 접목**: 제조업의 SOP(표준작업절차) 자동화, NVIDIA · VIAVI의 "망 변경 사전 시뮬레이션 후 적용" 에이전트 흐름
- **연동 NF · 신규 장비**: 변경관리(CM) 시스템 · 형상관리 DB 연동
- **기반**: MyAI · Compare(교차검증) 확장
- **태그**: 변경관리, 작업 안정성, 휴먼에러 예방

### 4. PCF 정책 · NF 설정 생성 및 사전 검증 Agent (Intent-to-Config)

"특정 지역 · 서비스에 QoS 정책 적용"처럼 운용자 의도(Intent)를 PCF 정책 규칙 · NF 설정 초안으로 변환하고, 적용 전에 규칙 충돌 · 문법 · 영향 범위를 검증합니다.

- **주요 기능**
  - 자연어 Intent → PCF 정책(PCC Rule) · NF 설정 초안 생성
  - 기존 정책과의 충돌 · 중복 · 누락 검사, 규칙 기반 Validator로 2중 검증
  - 테스트베드(Digital Twin)에서 사전 적용 시뮬레이션 후 승인 요청
- **왜 Local LLM인가**: 정책 · 설정 원본은 망 운영의 핵심 자산이며 외부 유출 시 보안 위협
- **기대 효과**: 정책 설계 리드타임 단축, 설정 오류로 인한 서비스 장애 예방
- **타 산업 사례 → 접목**: Orange Innovation의 LLM 기반 5G Core 자율 설정 관리(AICOM, GitOps), GSMA Open-Telco LLM Benchmarks의 TeleYAML(Intent→설정) — 범용 모델 점수가 낮아 **도메인 특화 + 규칙 검증 결합(Hybrid)** 이 필요하다는 결론 → 사내 Local LLM 튜닝으로 대응
- **연동 NF · 신규 장비**: PCF · 정책 관리 시스템 연동 → **Policy/Config Validator 서버 + 코어 Digital Twin 테스트베드**
- **기반**: DPI(재작성 · 구조화) 확장
- **태그**: PCF, 설정 자동화, 사전검증

### 5. NWDAF 연동 자연어 망 분석 Agent (Intent 기반 Analytics)

NWDAF가 제공하는 Analytics(NF 부하, 가입자 이동성, QoS 지속성, 비정상 행위 등)를 운용자가 자연어로 질의하면, Agent가 적절한 Analytics를 구독 · 조회하고 결과를 해석해 리포트로 제공합니다.

- **주요 기능**
  - 자연어 질의 → NWDAF Analytics ID 매핑 · 구독/조회 자동화
  - 분석 결과 요약 · 원인 설명 · 이상 구간 하이라이트
  - 정기 분석 리포트 자동 생성 (지역 · 서비스 · 시간대별)
- **왜 Local LLM인가**: NWDAF 데이터는 가입자 식별 · 위치 · 이용 패턴을 포함한 민감 데이터
- **기대 효과**: NWDAF 분석 활용도 확대, 분석 담당자 업무 시간 단축, 망 최적화 의사결정 가속
- **타 산업 사례 → 접목**: 2026년 IntAgent(NWDAF 기반 Intent LLM Agent), LLM-Enabled NWDAF(Free5GC 기반, 자연어 제어) 연구 · 에너지 분야 "Historian 데이터 → 자연어 추세 분석"
- **연동 NF · 신규 장비**: NWDAF(AnLF/MTLF) 연동 → **NWDAF LLM Analytics 확장 모듈** (신규요금제 제안 기능과 수집 파이프라인 공유)
- **기반**: 신규요금제 제안(NWDAF 연동) 확장
- **태그**: NWDAF, 망 분석, Intent

### 6. 시그널링 폭주 예측 · 용량 계획 Agent

NF별 부하 · 세션 · 시그널링 트렌드와 대형 행사 · 재난 · 명절 같은 외부 이벤트를 함께 분석해 시그널링 폭주(Storm)와 용량 부족을 사전에 경고하고, 증설 · 과부하 제어 대응안을 제안합니다.

- **주요 기능**
  - NF 부하 · 시그널링 추세 분석 및 이벤트 연계 과부하 예측
  - 과부하 제어 · 트래픽 분산 대응안 제안 (운용자 승인 후 적용)
  - 증설 시점 · 규모 산정 근거가 담긴 용량 계획 리포트 자동 작성
- **왜 Local LLM인가**: 망 용량 · 부하 데이터는 경쟁 · 보안상 민감한 운영 정보
- **기대 효과**: 대규모 장애 예방(안정성), 증설 투자 최적화(CAPEX 효율)
- **타 산업 사례 → 접목**: 전력 · 유틸리티의 수요 예측 · 이상 부하 감지, IBM이 제시한 5G Core 시그널링 스톰 대응 에이전트
- **연동 NF · 신규 장비**: NWDAF NF Load Analytics · PM 데이터 · 외부 이벤트 캘린더 연동
- **기반**: Compare · MyTrip(외부 정보 결합) 확장
- **태그**: 용량관리, 과부하 예방, 안정성

### 7. 코어 시그널링 보안 위협 탐지 · 설명 Agent

Diameter · GTP-C · SIP · SBI(HTTP/2) 시그널링을 가입자 · 시간 단위로 교차 분석해, 개별 프로토콜에서는 정상처럼 보이는 위치 추적 · 세션 가로채기 · 비정상 등록 시도를 탐지하고 운용자가 이해할 수 있는 설명과 차단 규칙 후보를 만듭니다.

- **주요 기능**
  - 프로토콜 간 교차 분석으로 이상 시그널링 탐지 (HSS · AMF · PCF 연계)
  - 탐지 근거를 자연어로 설명 (비전문가도 판단 가능)
  - 시그널링 방화벽 차단 규칙 후보 · 보안 보고서 생성
- **왜 Local LLM인가**: 시그널링 원본은 통신비밀 · 가입자 위치정보로 외부 처리 절대 불가
- **기대 효과**: 코어망 보안 사고 예방, 보안 관제 분석 시간 단축, 규제 대응
- **타 산업 사례 → 접목**: SS7 · Diameter · GTP 통합 이상탐지 연구(2026, 룩셈부르크 LIST), Enea · Orange의 AI 시그널링 방화벽 · 탐지 서비스, 금융권 이상거래탐지(FDS)의 "탐지 + 설명" 구조
- **연동 NF · 신규 장비**: 시그널링 미러링/Probe 연동 → **Signaling Insight Probe (Local LLM 내장 분석 장비)** 신규 개발
- **기반**: DPI(문맥 분석) 응용
- **태그**: 코어 보안, 시그널링, 이상탐지

### 8. HSS · UDM 가입자 데이터 정합성 감사 Agent

HSS/UDM · PCF · 과금 · 고객 시스템 간 가입자 프로파일(서비스 권한, 정책, 요금제 매핑)의 불일치를 주기적으로 찾아내고, 원인 추정과 정정 작업안을 생성합니다.

- **주요 기능**
  - 시스템 간 가입자 프로파일 비교 · 불일치 탐지 (규칙 엔진)
  - 불일치 유형 분류 · 원인 추정 · 영향 설명 (LLM)
  - 정정 작업안 · 감사 보고서 자동 생성 (승인 후 일괄 반영)
- **왜 Local LLM인가**: 가입자 식별정보(IMSI/MSISDN)와 서비스 권한 정보는 개인정보 · 핵심 자산
- **기대 효과**: 프로파일 오류로 인한 서비스 장애 · 과금 오류 · VoC 예방, 감사 대응 자동화
- **타 산업 사례 → 접목**: 금융권의 원장 대사(Reconciliation) · 감사 문서 자동화를 가입자 데이터 대사에 적용 (공개된 직접 사례는 없어 PoC로 검증 필요)
- **연동 NF · 신규 장비**: HSS/UDM · PCF · 과금(OCS/CHF) 조회 인터페이스 연동
- **기반**: Compare(교차검증) 확장
- **태그**: HSS/UDM, 데이터 품질, 감사

### 9. 사내 생성형 AI 보안 Gateway (개발 · 운용자용)

코어망 설계 · 개발 · 운용 인력이 외부 AI(ChatGPT · Gemini 등)를 쓸 때, 프롬프트 속 장비 설정 · IP · 소스코드 · 가입자 정보를 Local LLM이 먼저 탐지 · 마스킹 · 재작성한 뒤 전달하고 사용 이력을 감사 로그로 남깁니다.

- **주요 기능**
  - 설정 · IP · 계정 · 소스코드 · 가입자 정보 탐지 및 마스킹 / 일반화 재작성
  - 부서 · 직급별 사용 정책 적용, 위험 요청 차단
  - 사용 이력 감사(Audit) 로그 · 통계 리포트
- **왜 Local LLM인가**: 민감정보는 외부로 나가기 "전에" 걸러야 하므로 필터 자체가 반드시 사내 서버에 있어야 함
- **기대 효과**: 외부 AI 활용은 허용하면서 망 정보 유출 사고 예방, 보안 · 컴플라이언스 감사 대응
- **타 산업 사례 → 접목**: 금융 · 법무 · 의료권의 사내 문서 요약 · AI 사용 통제 Gateway
- **연동 NF · 신규 장비**: 사내 프록시 · SSO 연동
- **기반**: DPI 확장 · 즉시 적용 가능
- **태그**: 보안, 컴플라이언스, 전사 공통

### 10. VoC ↔ 코어망 품질 연계 분석 Agent

고객센터 불만(VoC) · 상담 요약을 Local LLM이 분류해 지역 · 서비스 · 시간대별로 묶고, 같은 구간의 NWDAF QoE · 코어 KPI · 장애 이력과 자동 매칭해 "고객이 체감한 품질 문제"를 망 원인과 연결합니다.

- **주요 기능**
  - VoC · 상담 요약 자동 분류 (지역 · 서비스 · 증상)
  - 동일 구간 NWDAF QoE · 코어 KPI · 장애 이력 자동 매칭
  - 품질 이슈 조기 경보 · 부서 간 협업 티켓 자동 생성
- **왜 Local LLM인가**: 상담 내용 · 가입자 정보는 개인정보로 외부 LLM 전송 시 개인정보보호법 · 정보통신망법 리스크
- **기대 효과**: 고객 체감 품질 이슈 조기 발견, 고객센터 ↔ 망 운용 부서 간 원인 분석 시간 단축
- **타 산업 사례 → 접목**: 제조업의 "고객 클레임 ↔ 생산 품질 데이터" 연계 분석(SPC · MES 연동 Copilot)
- **연동 NF · 신규 장비**: 고객센터 VoC 시스템 · NWDAF(QoE) · OSS 연동
- **기반**: MyAI · 신규요금제 제안(NWDAF 수집) 확장
- **태그**: VoC, 품질관리, 부서 간 연계

---

## STEP 3. 신규 개발 제안 연동 장비 · 모듈

| 장비 · 모듈 | 역할 | 관련 TOP 10 |
|---|---|---|
| **MyAI Core AI Appliance** | SKT 유휴서버 + GPU + Local LLM + Agent 플랫폼을 코어망 전용 어플라이언스로 패키징 (폐쇄망 설치) | 전체 공통 |
| Core AIOps 수집 어댑터 | 각 NF FM/PM · Syslog 수집 · 정규화, OSS/EMS 병행 연동 | ①, ③, ⑥ |
| NWDAF LLM Analytics 확장 모듈 | NWDAF Analytics 구독/조회 · 자연어 해석 계층 | ⑤, ⑥, ⑩, 신규요금제 |
| Policy/Config Validator + Digital Twin | 정책 · 설정 규칙 검증과 사전 적용 시뮬레이션 | ③, ④ |
| Signaling Insight Probe | 시그널링 미러링 수집 + Local LLM 분석 내장 | ⑦ |
| 사내 Telco 지식 그래프 서버 | 3GPP · 벤더 매뉴얼 · 사내 문서 · 이력 RAG 저장소 | ②, ① |

---

## STEP 4. 단계별 RoadMap

| 단계 | 제목 | 내용 |
|---|---|---|
| PHASE 0 · 완료 | 기반 PoC 구축 | SKT 유휴서버 + GPU Local LLM 환경 / MyAI · DPI · Compare · MyTrip Agent / 신규요금제 제안(NWDAF) 개발 중 |
| PHASE 1 · 단기 | 운용 효율 Quick-Win | ② 지식베이스 RAG / ⑨ AI 보안 Gateway / ① 장애 RCA Copilot(조회 · 보고서 중심) |
| PHASE 2 · 중기 | 운용 안정성 강화 | ③ MOP · 변경 리스크 검토 / ④ PCF 정책 · 설정 사전검증 / ⑥ 시그널링 폭주 · 용량 예측 |
| PHASE 3 · 장기 | 신규 서비스 · 연동 장비 | ⑤ NWDAF Intent 분석 / ⑦ 시그널링 보안 / ⑧ HSS 정합성 / ⑩ VoC 연계 / Core AI Appliance 제품화 |

---

※ TOP 10은 SKT Core Network 부서(PCF · NWDAF · HSS · NAG 등 표준 장비 설계/개발/운용)의 업무 특성과 망 정보 · 가입자 정보 · 통신비밀 등 데이터 외부 반출 제약을 기준으로 정리한 검토안입니다. 타 산업 사례 중 상당수는 연구 · 벤더 발표 단계이므로, 기대 효과의 정량 수치는 PoC를 통해 검증이 필요합니다.

### 참고 사례 (2026-12 조사)

- IntAgent: NWDAF-Based Intent LLM Agent — https://arxiv.org/html/2601.13114v1
- LLM-Enabled NWDAF (Free5GC 기반 자연어 제어) — https://arxiv.org/html/2606.11877v1
- AICOM: LLM 기반 5G Core 자율 설정 관리 (Orange Innovation, IFIP Networking 2026) — https://dl.ifip.org/db/conf/networking/networking2026/1571255341.pdf
- GSMA Open-Telco LLM Benchmarks (TeleYAML · 3GPP-TSG) — https://www.gsma.com/newsroom/article/gsma-open-telco-llm-benchmarks-ranks-frontier-ai-models-for-telco-ai-revealing-critical-gap-in-network-automation-readiness/
- GSMA Foundry · Khalifa University TelecomGPT — https://www.gsma.com/newsroom/press-release/gsma-foundry-and-khalifa-university-to-accelerate-ai-innovation-with-the-development-of-telecomgpt
- NVIDIA, 통신 운용 AI Agent (DTW Ignite 2026) — https://blogs.nvidia.com/blog/2026/06/22/telecom-ai-agents-dtw-ignite-2026/
- IBM, 통신망 저수준 Agent 제어와 신뢰 — https://www.ibm.com/think/insights/low-level-agent-control-bridges-trust-gap
- SS7 · Diameter · GTP 교차 프로토콜 이상 분석 — https://arxiv.org/html/2603.15344v1
- Enea, AI 기반 시그널링 방화벽 — https://www.enea.com/info/ai-driven-signaling-firewalls-for-ss7-diameter-and-gtpc-research-development-and-eneas-approach/
- 제조 온프레미스 Plant Copilot — https://ifactoryapp.com/article/on-premise-llm-plant-copilot-air-gapped
- 에너지 · 유틸리티 Local AI 활용 (제어 금지 원칙) — https://ggufloader.github.io/use-cases/how-local-ai-automates-energy-utilities.html

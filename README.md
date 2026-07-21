# voice-insight-platform

> 온프레미스 환경에서 동작하는 한국어 상담 녹취 분석 및 RAG 챗봇 플랫폼

voice-insight-platform는 상담 녹취 파일을 수집하여 **STT(Speech-to-Text), 화자분리, 개인정보 마스킹, Text Analytics, 인사이트 대시보드 및 근거 기반 RAG 챗봇**을 제공하는 온프레미스 AI 플랫폼입니다.

외부 AI API에 의존하지 않고 NAS, 애플리케이션 서버 및 단일 GPU 서버를 활용해 전체 파이프라인을 직접 운영하는 것을 목표로 합니다.

> On-premise Korean call intelligence platform with STT, text analytics, insight dashboards, and a citation-based RAG chatbot.

---

## 1. 프로젝트 배경

상담 녹취는 지속적으로 쌓이지만, 사람이 모든 통화 내용을 직접 확인하고 분석하기는 어렵습니다.

특히 다음과 같은 정보를 수작업으로 추출하려면 많은 시간이 필요합니다.

- 고객의 주요 문의 목적
- 상담 유형 및 주요 토픽
- 상담 해결 여부
- 고객 불만 원인
- 필수 고지 수행 여부
- 상담원별 품질지표
- 후속 조치가 필요한 상담
- 특정 문제와 관련된 실제 상담 사례

voice-insight-platform는 녹취 수집부터 분석 결과 제공까지의 전 과정을 자동화하고, 사용자가 자연어로 상담 데이터를 검색하고 분석할 수 있도록 설계되었습니다.

---

## 2. 프로젝트 목표

- 한국어 상담 녹취의 자동 수집 및 표준화
- STT 기반 Transcript 생성
- 상담원과 고객 화자분리
- 개인정보 탐지 및 마스킹
- LLM 기반 Text Analytics
- 상담 유형, 토픽, 해결 여부 및 QA 항목 분석
- 상담 통계 및 인사이트 대시보드 제공
- 근거 구간을 제시하는 RAG 챗봇 구현
- 단일 GPU 환경에서의 안정적인 AI 추론
- 실패 복구가 가능한 비동기 처리 파이프라인 구현
- 모델 및 프롬프트 버전 관리

---

## 3. 주요 기능

### 녹취 처리

- 녹취 파일 업로드 및 NAS 폴더 수집
- 파일 체크섬 기반 중복 처리 방지
- 음원 포맷 표준화
- VAD 기반 무음 구간 제거
- 한국어 STT
- 화자분리
- 단어 및 문장 단위 타임스탬프
- 처리 상태 및 실패 이력 관리

### Text Analytics

- 상담 내용 요약
- 상담 Intent 분류
- 주요 Topic 추출
- 고객 요구사항 추출
- 해결 및 미해결 여부 판단
- 후속 조치 추출
- 필수 고지 및 QA 체크리스트 분석
- 상담원과 고객의 발화 비율 분석
- 부정적 표현 및 주요 불만 구간 탐지
- 분석 결과별 근거 Transcript 연결

### 인사이트 대시보드

- 기간별 상담량
- 상담 유형별 통계
- 주요 Topic 추이
- 해결 및 미해결 비율
- 상담원별 QA 지표
- 필수 고지 준수율
- 부정적 표현 발생 추이
- 상담 목록 검색 및 상세 조회
- Transcript와 오디오 재생 위치 연동

### RAG 챗봇

- 개별 상담 내용 질의
- 전체 상담 데이터 분석
- 메타데이터 필터 검색
- 키워드 및 의미 기반 Hybrid Search
- 답변 근거 녹취 표시
- 통화 ID 및 타임스탬프 인용
- 사용자 권한에 따른 검색 범위 제한

---

## 4. 현재 개발 상태

> 이 저장소는 현재 개발 중입니다. 구현 상태는 아래 체크리스트를 기준으로 관리합니다.

### Phase 1 — 녹취 처리 MVP

- [ ] 프로젝트 기본 구조
- [ ] Docker Compose 개발 환경
- [ ] 녹취 파일 업로드
- [ ] NAS 폴더 수집
- [ ] 음원 표준화
- [ ] STT 처리
- [ ] Transcript 저장
- [ ] 작업 상태 관리
- [ ] 상담 목록 페이지
- [ ] 상담 상세 페이지
- [ ] 오디오와 Transcript 타임스탬프 연동

### Phase 2 — TA 분석

- [ ] 화자분리
- [ ] 개인정보 마스킹
- [ ] 상담 요약
- [ ] Intent 분류
- [ ] Topic 추출
- [ ] 해결 여부 분석
- [ ] 후속 조치 추출
- [ ] QA 체크리스트
- [ ] 분석 근거 구간 연결
- [ ] TA 인사이트 대시보드

### Phase 3 — RAG 챗봇

- [ ] Transcript Chunk 생성
- [ ] Embedding 생성
- [ ] Vector DB 저장
- [ ] 메타데이터 필터 검색
- [ ] Hybrid Search
- [ ] Reranker
- [ ] 개별 상담 챗봇
- [ ] 전체 상담 분석 챗봇
- [ ] 근거 및 타임스탬프 인용

### Phase 4 — 운영 안정화

- [ ] 사용자 인증
- [ ] 조직 및 팀 권한
- [ ] PostgreSQL Row-Level Security
- [ ] 개인정보 원문 열람 권한
- [ ] 감사 로그
- [ ] 작업 자동 재시도
- [ ] 실패 작업 재처리
- [ ] GPU 작업 우선순위
- [ ] 모니터링 대시보드
- [ ] 백업 및 복구 테스트
- [ ] 성능 및 품질 평가

---

## 5. 시스템 아키텍처

```mermaid
flowchart TD
    USER[사용자] --> WEB[Next.js Web]
    WEB --> PROXY[Caddy / Nginx]
    PROXY --> API[FastAPI Backend]
    PROXY --> AUTH[Keycloak]

    API --> DB[(PostgreSQL)]
    API --> QUEUE[(Redis)]
    API --> VECTOR[(Qdrant)]

    QUEUE --> CPU[CPU Worker]
    QUEUE --> GPU[GPU Inference Worker]

    CPU --> NAS[(NAS)]
    CPU --> DB

    GPU --> STT[STT]
    GPU --> DIAR[화자분리]
    GPU --> LLM[LLM Text Analytics]
    GPU --> EMB[Embedding / Reranker]

    STT --> DB
    DIAR --> DB
    LLM --> DB
    EMB --> VECTOR
```

---

## 6. 장비 구성

| 장비 | 역할 |
|---|---|
| NAS | 원본 녹취, 변환 음원, 분석 결과 및 백업 저장 |
| 미니 서버 | Reverse Proxy, Web, 인증 및 모니터링 |
| PC 서버 | API, PostgreSQL, Redis, Qdrant 및 CPU Worker |
| RTX 5070 Ti PC | STT, 화자분리, LLM, Embedding 및 Reranker |

### GPU 운영 전략

RTX 5070 Ti의 제한된 VRAM 안에서 여러 AI 모델을 운영하기 위해 작업 우선순위를 적용합니다.

```text
1순위: 사용자 챗봇 요청
2순위: 신규 녹취 STT
3순위: 신규 TA 분석
4순위: Embedding 생성
5순위: 과거 데이터 재분석
```

업무시간에는 챗봇 응답을 우선하고, 대량 STT 및 Embedding 작업은 야간 배치로 처리하는 것을 목표로 합니다.

---

## 7. 녹취 처리 파이프라인

```mermaid
flowchart LR
    A[녹취 수집] --> B[파일 검증]
    B --> C[음원 표준화]
    C --> D[VAD]
    D --> E[STT]
    E --> F[화자분리]
    F --> G[타임스탬프 정렬]
    G --> H[텍스트 정규화]
    H --> I[개인정보 마스킹]
    I --> J[Text Analytics]
    J --> K[Chunk 생성]
    K --> L[Embedding]
    L --> M[통계 및 검색 반영]
```

### 처리 상태

각 녹취의 처리 상태는 다음과 같이 관리합니다.

```text
PENDING
RUNNING
SUCCESS
RETRY
FAILED
CANCELLED
```

작업 실패 시 지수 백오프 기반으로 자동 재시도하며, 최대 재시도 횟수를 초과한 작업은 실패 큐로 이동합니다.

---

## 8. 표준 Transcript 구조

STT 엔진과 분석 시스템의 결합도를 낮추기 위해 모든 STT 결과를 공통 Transcript Schema로 변환합니다.

```json
{
  "recording_id": "rec_001",
  "language": "ko",
  "duration": 372.4,
  "segments": [
    {
      "segment_id": 1,
      "speaker": "AGENT",
      "start": 0.52,
      "end": 4.82,
      "text": "안녕하세요 고객님, 무엇을 도와드릴까요?",
      "confidence": 0.91
    },
    {
      "segment_id": 2,
      "speaker": "CUSTOMER",
      "start": 5.03,
      "end": 9.24,
      "text": "지난달 결제 내역을 확인하고 싶어요.",
      "confidence": 0.88
    }
  ]
}
```

기존 STT 또는 외부 STT 결과도 Adapter를 통해 동일한 구조로 변환할 수 있도록 설계합니다.

---

## 9. Text Analytics 구조

LLM이 자유 형식의 문장을 반환하지 않도록 고정된 JSON Schema를 사용합니다.

```json
{
  "summary": "고객이 지난달 결제 내역을 문의했고 상담원이 조회 방법을 안내함",
  "intent": {
    "code": "PAYMENT_HISTORY",
    "label": "결제 내역 확인",
    "confidence": 0.91
  },
  "topics": [
    "결제",
    "청구",
    "모바일 앱"
  ],
  "resolution": {
    "status": "resolved",
    "confidence": 0.87,
    "evidence_segment_ids": [8, 9, 10]
  },
  "compliance": [
    {
      "rule_id": "GREETING_001",
      "passed": true,
      "evidence_segment_ids": [1]
    }
  ],
  "action_items": [
    {
      "owner": "customer",
      "action": "모바일 앱에서 지난달 결제 내역 확인"
    }
  ],
  "model_version": "local-llm-version",
  "prompt_version": "ta-v1.0",
  "schema_version": "1.0"
}
```

모든 AI 분석 결과에는 다음 정보를 저장합니다.

- 사용 모델 및 모델 버전
- 프롬프트 버전
- 결과 스키마 버전
- 분석 일시
- 신뢰도
- 근거 Segment
- 근거 시작 및 종료 시간

---

## 10. RAG 검색 구조

voice-insight-platform의 챗봇은 Vector Search만 사용하는 방식이 아니라 다음 검색 방식을 조합합니다.

```text
사용자 권한
+ 조직 및 팀 조건
+ 기간 및 상담원 필터
+ 키워드 검색
+ 의미 기반 검색
+ Reranking
```

### 질의 처리 예시

사용자 질문:

> 지난달 환불과 관련해 해결되지 않은 상담을 찾아줘.

처리 과정:

1. 질문에서 기간, Topic 및 해결 상태 추출
2. PostgreSQL에서 접근 가능한 상담 범위 확인
3. Vector DB에서 의미 기반 검색
4. 메타데이터 기반 필터 적용
5. 검색 결과 Reranking
6. 근거 Transcript를 기반으로 답변 생성
7. 답변에 통화 ID와 타임스탬프 표시

### 답변 예시

```text
지난달 환불 관련 미해결 상담은 총 14건입니다.

대표 사례:
- 통화 ID: rec_001
- 상담일: 2026-07-10
- 근거 구간: 08:32~08:51
- 내용: 담당 부서 확인 후 재연락이 필요하다고 안내한 상담입니다.
```

---

## 11. 기술 스택

### Frontend

- Next.js
- TypeScript
- Tailwind CSS
- shadcn/ui
- Apache ECharts

### Backend

- Python
- FastAPI
- SQLAlchemy
- Alembic
- PostgreSQL
- Redis
- Celery

### AI

- faster-whisper
- WhisperX
- Silero VAD
- pyannote.audio
- Local LLM
- BGE-M3 또는 Qwen Embedding
- Reranker

### Search

- PostgreSQL
- Qdrant
- OpenSearch 예정

### Infrastructure

- Ubuntu Server
- Docker
- Docker Compose
- NVIDIA Container Toolkit
- Caddy 또는 Nginx
- Keycloak

### Monitoring

- Prometheus
- Grafana
- Loki
- Uptime Kuma

---

## 12. 디렉터리 구조

```text
onprem-call-intelligence/
├── README.md
├── LICENSE
├── .env.example
├── docker-compose.yml
│
├── docs/
│   ├── architecture.md
│   ├── pipeline.md
│   ├── data-model.md
│   ├── security.md
│   ├── evaluation.md
│   └── troubleshooting.md
│
├── frontend/
│   ├── src/
│   └── Dockerfile
│
├── backend/
│   ├── app/
│   ├── tests/
│   └── Dockerfile
│
├── workers/
│   ├── ingest/
│   ├── audio/
│   ├── analytics/
│   └── embedding/
│
├── inference/
│   ├── stt/
│   ├── diarization/
│   ├── llm/
│   └── embedding/
│
├── database/
│   ├── migrations/
│   └── init/
│
├── monitoring/
│   ├── prometheus/
│   └── grafana/
│
├── scripts/
│   ├── setup.sh
│   ├── backup.sh
│   └── restore.sh
│
└── sample-data/
    ├── audio/
    └── transcript/
```

---

## 13. 실행 방법

> 현재 개발 중인 프로젝트이므로 실행 방법은 구현 단계에 따라 변경될 수 있습니다.

### 요구사항

- Docker
- Docker Compose
- NVIDIA Driver
- NVIDIA Container Toolkit
- CUDA 지원 NVIDIA GPU
- 최소 16GB RAM
- 권장 32GB 이상의 RAM

### 저장소 복제

```bash
git clone https://github.com/<hyeonil98>/voice-insight-platform.git
cd voice-insight-platform
```

### 환경변수 설정

```bash
cp .env.example .env
```

예시:

```env
POSTGRES_DB=voice-insight-platform
POSTGRES_USER=voice-insight-platform
POSTGRES_PASSWORD=change-me

REDIS_URL=redis://redis:6379/0
QDRANT_URL=http://qdrant:6333

NAS_AUDIO_PATH=/data/audio
NAS_RESULT_PATH=/data/result

JWT_SECRET=change-me
```

### 서비스 실행

```bash
docker compose up -d
```

### 실행 상태 확인

```bash
docker compose ps
```

### 로그 확인

```bash
docker compose logs -f
```

---

## 14. 품질 평가 계획

모델의 성능을 객관적으로 비교하기 위해 별도의 한국어 상담 평가 데이터셋을 구성합니다.

### STT 평가

- Character Error Rate
- Word Error Rate
- 숫자 및 고유명사 인식 정확도
- 화자별 발화 매핑 정확도
- 1시간 녹취 처리시간
- Real-Time Factor
- 평균 및 최대 GPU VRAM

### Text Analytics 평가

- Intent 분류 정확도
- Topic 추출 정확도
- 해결 여부 판단 정확도
- 필수 고지 탐지 Precision/Recall/F1
- 근거 Segment 일치율
- JSON Schema 준수율

### RAG 평가

- Recall@K
- MRR
- 근거 포함률
- 잘못된 통화 인용 비율
- 답변 생성 시간
- 권한 범위를 벗어난 데이터 노출 여부

### 벤치마크 결과

> 실제 측정이 완료되면 아래 표를 업데이트합니다.

| 평가 항목 | 결과 | 환경 |
|---|---:|---|
| 1시간 녹취 처리시간 | 측정 예정 | RTX 5070 Ti |
| STT 오류율 | 측정 예정 | 한국어 상담 평가셋 |
| Intent 정확도 | 측정 예정 | 평가 데이터셋 |
| 해결 여부 정확도 | 측정 예정 | 평가 데이터셋 |
| RAG Recall@5 | 측정 예정 | 상담 검색 평가셋 |
| 평균 챗봇 응답시간 | 측정 예정 | Local LLM |

---

## 15. 개인정보 및 보안

상담 녹취와 Transcript에는 개인정보가 포함될 수 있으므로 다음 원칙을 적용합니다.

- 원본 Transcript와 마스킹 Transcript 분리
- 주민등록번호, 전화번호, 계좌번호 및 카드번호 마스킹
- 원본 오디오 다운로드 권한 분리
- 조직 및 팀 단위 데이터 접근 제한
- PostgreSQL Row-Level Security 적용
- 개인정보 원문 조회 감사 로그 기록
- NAS Snapshot 및 암호화된 백업
- 외부 LLM API로 원본 녹취 전송 금지
- 데모 데이터에는 실제 개인정보 사용 금지

이 저장소에 포함되는 샘플 녹취는 직접 제작하거나 비식별화된 데이터만 사용합니다.

---

## 16. 설계 원칙

### 모델 비종속성

STT 및 LLM 결과를 공통 스키마로 변환하여 모델 교체가 전체 시스템에 영향을 주지 않도록 설계합니다.

### 근거 기반 분석

AI 분석 결과에는 반드시 근거 Transcript와 타임스탬프를 연결합니다.

### 멱등성

동일한 파일이나 작업이 여러 번 요청되더라도 중복 데이터가 생성되지 않도록 처리합니다.

### 추적 가능성

모든 결과에 모델, 프롬프트, 스키마 및 데이터 버전을 저장합니다.

### 최소 권한

사용자는 자신에게 허용된 조직, 팀 및 상담 데이터만 조회할 수 있습니다.

### 실패 복구

각 처리 단계를 독립적인 작업으로 분리하고 실패한 단계부터 재처리할 수 있도록 구성합니다.

---

## 17. 알려진 한계

- STT 정확도는 통화 품질과 배경 소음의 영향을 받습니다.
- 화자분리는 겹쳐 말하는 구간에서 오류가 발생할 수 있습니다.
- 화자분리 결과만으로 상담원과 고객을 항상 정확히 구분할 수는 없습니다.
- LLM 기반 감성 및 해결 여부 분석은 실제 상황과 다를 수 있습니다.
- 단일 GPU 환경에서는 STT와 챗봇 요청이 동시에 발생할 때 지연될 수 있습니다.
- AI 분석 결과는 상담 품질평가를 보조하기 위한 것이며 최종 판단을 대체하지 않습니다.

---

## 18. 문서

- [시스템 아키텍처](docs/architecture.md)
- [처리 파이프라인](docs/pipeline.md)
- [데이터 모델](docs/data-model.md)
- [보안 및 개인정보](docs/security.md)
- [모델 평가](docs/evaluation.md)
- [문제 해결](docs/troubleshooting.md)

---

## 19. 기여 방법

현재는 개인 포트폴리오 및 연구 목적으로 개발하고 있습니다.

버그 제보와 기능 제안은 GitHub Issues를 이용해 주세요.

### 브랜치 전략

- `main`: 항상 실행 가능한 상태를 유지하는 기본 브랜치. 직접 커밋 대신 PR을 통해 병합합니다.
- `feature/<내용>`: 신규 기능 개발
- `fix/<내용>`: 버그 수정
- `docs/<내용>`: 문서 변경
- `chore/<내용>`: 빌드, 설정, 의존성 등 부수 작업

### 커밋 메시지 규칙 (Conventional Commits)

```text
<type>: <subject>

feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 변경
chore: 설정, 빌드, 의존성 등 코드 외 변경
refactor: 기능 변경 없는 코드 구조 개선
test: 테스트 추가 및 수정
```

### 작업 절차

1. 저장소 Fork (외부 기여자) 또는 Branch 생성 (`feature/*`, `fix/*`, `docs/*`, `chore/*`)
2. 변경사항 Commit (Conventional Commits 형식)
3. `main`으로 Pull Request 생성
4. 리뷰 및 머지

---

## 20. 라이선스

이 프로젝트는 라이선스 검토 중입니다.

사용하는 STT, 화자분리, LLM 및 Embedding 모델은 각각 별도의 라이선스를 가질 수 있습니다. 상업적 사용 전 각 모델과 라이브러리의 라이선스를 확인해야 합니다.

---

## 21. 작성자

- GitHub: [@hyeonil98](https://github.com/hyeonil98)
- Repository: [voice-insight-platform](https://github.com/hyeonil98/voice-insight-platform)

---

## 22. 프로젝트 상태

```text
Status: In Development\
Deployment: On-Premise
Primary Language: Korean
```

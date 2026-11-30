# Spec2Win — RFP 기술 검토 LLM 보조 워크플로우

> 수백 쪽 전력 설비 입찰 RFP에서 **지켜야 할 조건은 빠짐없이, 내세울 강점은 근거와 함께** 찾아 주는 시스템입니다. "시스템이 찾고, 엔지니어가 정합니다."

> [!NOTE]
> SKKU × LS AI CAMPUS 1기 2조 최종 프로젝트(2026-10-16 ~ 11-10, 4인 팀)의 공개 사본입니다(팀원 동의, 고객 원문 제외 — [data.md](docs/data.md)). 저는 **조장·PM, 오케스트레이터·판정·AI 추출**을 맡았고, 수료 뒤 **혼자** 작업 대기열·LLM 품질 평가·AI 호출 관측·Langfuse 연동을 더했습니다([06 내 기여](docs/06-my-contribution.md)).

## 한눈에

- **입력**: RFP docx·PDF
- **출력**: 요구사항 → 제품 비교 판정, 일탈·질의 초안, 보증값 후보, 손실 환산, 제안 포인트, 부서별 협조 요청, 결재 뒤 영업 인계 패키지. **모든 결과에 원문 위치**가 붙고, 확정은 사람이 합니다.
- **실제 입찰 서식 1건**: 6분 16초에 요구사항 4,891줄·보증값 후보 1,710칸·먼저 볼 일탈·질의 19건, 원문 위치 정확도 100 %, 지어낸 값 0건([05 평가](docs/05-evaluation.md)).

```mermaid
flowchart LR
    U["RFP 등록"] --> D["문서 처리<br/>읽기·분류·추출"]
    D --> R["검토 결과<br/>판정·검산·초안"]
    R --> H1{{"담당자 확인"}}
    H1 -- "상신" --> H2{{"승인자"}}
    H2 -- "승인" --> OUT["영업 인계"]
    H2 -. "반려" .-> H1
```

## 설계 원칙

- **판정·숫자는 코드만.** AI(Gemini)는 문장 구분·유형 보조·설명·초안만 쓰고, 코드가 근거·숫자를 대조해 어긋난 답은 버립니다. AI를 꺼도 판정은 같습니다.
- **흐름은 LangGraph 하나.** 담당자 확인·승인 대기에서 실제로 멈추고, 단계마다 PostgreSQL에 checkpoint를 남겨 실패해도 멈춘 단계부터 이어 갑니다.

## 수료 뒤 혼자 더한 것

| 강점 | 요약 |
|---|---|
| 안정적인 비동기 처리 | PostgreSQL 대기열 `FOR UPDATE SKIP LOCKED`, 실행 토큰으로 검토당 실행 하나, 처리기가 죽으면 멈춘 단계부터 다시 |
| LLM 품질 평가 | 평가셋 78문항·주입 시험 10쌍을 코드로 채점, 3번 반복·문항 단위 회귀 판단, 프롬프트를 바꾼 PR에서 CI가 막음(PR #25 76.7 % 차단) |
| AI 호출 관측·Langfuse | 호출마다 단계·역할·모델·토큰·결과를 해시로 기록(OpenTelemetry), 평가를 통과한 프롬프트만 운영으로 |
| 재현 가능한 평가 | `rfp-db eval-demo --create` 한 번으로 합성 RFP 생성·정답지 셋 채점(95 % 구간), CI에서 AI 없이 e2e |

그 밖의 작업(로그인·세션, 실행 소유권 확인, 비용 상한, 모델 비교 도구, SonarQube 전수 분류)은 [06 내 기여](docs/06-my-contribution.md#강점별-근거)에 있습니다.

## 기술 스택

Python 3.12 · FastAPI · LangGraph · PostgreSQL 16 · Gemini · Langfuse(선택) · pdfplumber · Tesseract OCR · React 19 · Vite · TypeScript · OpenSpec · GitHub Actions · Docker Compose

## 실행하기

```bash
cp .env.example .env        # GEMINI_API_KEY를 비우면 규칙만으로 동작
docker compose up --build   # 화면 :5173, API :8000
docker compose exec backend rfp-db seed-products
docker compose exec backend rfp-db set-password --login engineer
```

로컬 실행과 함께 GCP 서버에도 배포해 운영해 봤습니다. 합성 RFP로 시연(`rfp-db demo-setup`), 평가 재현(`rfp-db eval-demo --create`), 직접 실행·Langfuse 연동은 [docs/setup.md](docs/setup.md)를 보세요.

## 문서

[01 문제 정의](docs/01-problem.md) · [02 아키텍처](docs/02-architecture.md) · [03 의사결정 기록](docs/03-adr.md) · [04 장애 분석](docs/04-incidents.md) · [05 평가](docs/05-evaluation.md) · [06 내 기여](docs/06-my-contribution.md) · [07 트러블슈팅](docs/07-troubleshooting.md) · [08 알려진 한계](docs/08-known-limits.md) · [용어집](docs/glossary.md)

## 저작권

팀 4명의 공동 저작물로, 포트폴리오 열람용이며 오픈소스 라이선스를 부여하지 않습니다(All rights reserved). 제품표 카탈로그 값과 제품 이름의 권리는 LS ELECTRIC에 있습니다.

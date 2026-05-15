# 개발 계획서 — vendor-master-normalizer

## 기본 정보
- 플러그인명: vendor-master-normalizer
- 목표: 거래처 마스터 표기 점검 시간을 주당 4~6시간에서 30분으로 단축하는 LLM 기반 거래처명 표준화 플러그인
- 대상 도메인: 재경/회계 업무 자동화
- 대상 사용자: 재경팀 인턴 (한솔피엔에스)

---

## 핵심기능
- 거래처명 정규화:
  ㈜/주식회사/공백/특수문자 등 표기 변이를 LLM으로 표준형 변환하고 신뢰도 스코어(0~1) 부여.
  임계치(기본 0.80) 미달 항목은 수동 검토 큐로 분리함.
- 유사 거래처 클러스터링:
  이름 유사도(difflib) + 사업자번호(있는 경우) 기반으로 중복·오등록 후보를 그룹핑하고 대표명을 제안함.
- 검토 큐 분리:
  신뢰도 임계치 미달 항목을 자동변환 목록과 분리하여 사람이 검토할 큐로 관리함.
- 수정 요청서 생성:
  정규화 결과 + 클러스터 리포트 + 수정 요청서 3시트 구성의 xlsx 파일을 자동 출력함.

---

## 업무 플로우

### 거래처 마스터 표준화
- Step 1. 데이터 입력:
  거래처 마스터 엑셀 파일 경로 지정. 신뢰도 임계치 설정(기본 0.80).
- Step 2. 컬럼 탐지:
  입력 파일의 컬럼 구조를 동적으로 파악하여 거래처명·사업자번호 컬럼 식별.
- Step 3. LLM 정규화:
  거래처명별 표준형 변환 + 신뢰도 스코어링. 임계치 미달은 검토 큐 분리.
- Step 4. 유사도 클러스터링:
  이름 유사도 + 사업자번호 기반 중복·오등록 후보 그룹핑.
- Step 5. 결과 저장:
  정규화 결과를 JSON으로 저장 후 xlsx 수정 요청서 생성으로 전환.

### 수정 요청서 생성
- Step 1. 결과 확인:
  정규화 결과 JSON 파일 경로 확인.
- Step 2. xlsx 빌드:
  Sheet1(정규화) + Sheet2(클러스터) + Sheet3(수정요청서) 3시트 xlsx 자동 생성.

---

## 기술 요구사항

### 기술 스택
| 기술 | 용도 | 버전 |
|------|------|------|
| Python | 런타임 | 3.10+ |
| openpyxl | xlsx 읽기/쓰기 | 3.1+ |
| difflib | 이름 유사도 계산 | 내장 |
| Claude Code | LLM 정규화 (내부 처리) | 내장 |

### 커스텀 도구 개발 계획
추가 커스텀 도구 없음. 공유자원(openpyxl 기반 xlsx-builder)과 Claude Code 내장 도구만 활용함.

---

## 공유자원

| 자원 유형 | 자원명 | 자원 경로 |
|----------|--------|------------|
| 가이드 | combine-prompt | C:\Users\a0102\plugins\dmap\resources\guides\combine-prompt.md |
| 가이드 | call-subagent | C:\Users\a0102\plugins\dmap\resources\guides\call-subagent.md |
| 가이드 | xlsx-build-guide | C:\Users\a0102\plugins\dmap\resources\guides\office\xlsx-build-guide.md |
| 템플릿 | xlsx-builder-SKILL | C:\Users\a0102\plugins\dmap\resources\templates\office\xlsx-builder-SKILL.md |
| 샘플 | xlsx-build-sample | C:\Users\a0102\plugins\dmap\resources\samples\office\xlsx-build-sample.py |

---

## 플러그인 구조 설계

### 에이전트 구성 설계

#### 에이전트 목록 및 역할

| 에이전트 | 티어 | 역할 | 책임 |
|---------|------|------|------|
| explorer | LOW | 입력 엑셀 탐색·파싱 전문가 | 컬럼 구조 동적 탐지, 거래처명·사업자번호 컬럼 식별, 표기 변이 패턴 분석 |
| normalizer | MEDIUM | LLM 거래처명 정규화 전문가 | 표기 변이 → 표준형 변환(name-standardizer), 신뢰도 스코어링 + 검토 큐 분리(confidence-scorer) |
| cluster-analyst | MEDIUM | 유사도 클러스터링 전문가 | difflib 기반 이름 유사도 + 사업자번호 기반 중복·오등록 후보 그룹핑 |
| report-writer | LOW | xlsx 수정 요청서 빌드 전문가 | Sheet1(정규화) + Sheet2(클러스터) + Sheet3(수정요청서) xlsx 생성 |

#### 에이전트 간 의존성

```
normalize 스킬
  └→ explorer        (Phase 1: 입력 탐색)
  └→ normalizer      (Phase 2: 정규화)
       ├─ name-standardizer  (표준형 변환)
       └─ confidence-scorer  (신뢰도 스코어링)
  └→ cluster-analyst (Phase 3: 클러스터링)

generate-xlsx 스킬
  └→ report-writer   (Phase 2: xlsx 빌드)
```

---

#### 스킬 목록

| 스킬명 | 유형 | 필수 | 설명 | 워크플로우 |
|--------|------|:----:|------|-----------|
| setup | Setup | 필수 | 의존성 설치, 환경 초기화 | openpyxl 설치 확인, 환경변수 설정 |
| normalize | Orchestrator | 필수 | 거래처 마스터 표준화 메인 워크플로우 | explorer→normalizer→cluster-analyst 순차 실행 |
| generate-xlsx | Orchestrator | 필수 | 수정 요청서 xlsx 생성 (1단계 패턴) | report-writer 위임 |
| help | Help | 권장 | 사용 안내 즉시 출력 | 즉시 출력 (탐색 없음) |

---

#### 스킬 워크플로우

**normalize (Orchestrator)**
```
Phase 0: 입력 수집
  - 파일 경로(필수), 신뢰도 임계치(선택, 기본 0.80)
Phase 1: 탐색·파싱 → Agent: explorer
  - 컬럼 구조 파악, 거래처명 컬럼 탐지, 표기 변이 패턴 분석
  - 출력: parsed_data.json (PLUGIN_DIR/output/.temp/)
Phase 2: 정규화 → Agent: normalizer
  - name-standardizer: 표기 변이 → 표준형
  - confidence-scorer: 신뢰도 스코어 + 검토 큐 분리
  - 출력: normalized_data.json
Phase 3: 클러스터링 → Agent: cluster-analyst
  - 유사도 클러스터링 수행
  - 출력: cluster_data.json
Phase 4: 결과 확인
  - 요약 보고 (자동변환 N건, 검토필요 M건, 클러스터 K그룹)
  - generate-xlsx 전환 여부 확인
```

**generate-xlsx (Orchestrator)**
```
Phase 1: 입력 확인
  - normalized_data.json + cluster_data.json 경로 확인
Phase 2: xlsx 빌드 → Agent: report-writer
  - Sheet1: 정규화 매핑 (원문/표준형/신뢰도/상태)
  - Sheet2: 클러스터 리포트 (클러스터 ID/거래처 목록/대표명 제안)
  - Sheet3: 수정 요청서 (정식 양식 + 근거)
  - 출력: vendor-master-correction-YYYYMMDD.xlsx
Phase 3: 파일 검증
  - 파일 존재·크기 확인 (실패 시 재시도 ≤3)
```

---

### Gateway 설정 설계

#### install.yaml (설치 매니페스트)

```yaml
runtime_dependencies:
  - name: openpyxl
    description: "xlsx 읽기/쓰기용 Python 라이브러리"
    runtime: python
    install: "pip install openpyxl"
    check: "python -c \"import openpyxl\""
    required: true
```

#### runtime-mapping.yaml (추상 → 구체 매핑)

```yaml
tier_mapping:
  HEAVY:
    claude-code: claude-opus-4-7
    cursor: claude-opus-4-7
    codex: gpt-5.4
    antigravity: claude-opus-4-7
  HIGH:
    claude-code: claude-opus-4-7
    cursor: claude-opus-4-7
    codex: gpt-5.4
    antigravity: claude-opus-4-7
  MEDIUM:
    claude-code: claude-sonnet-4-6
    cursor: claude-sonnet-4-6
    codex: gpt-5.4-mini
    antigravity: claude-sonnet-4-6
  LOW:
    claude-code: claude-haiku-4-5-20251001
    cursor: claude-haiku-4-5-20251001
    codex: gpt-5.4-mini
    antigravity: claude-haiku-4-5-20251001

tool_mapping:
  # builtin 도구(Read, Write, Bash)는 런타임 내장 처리 — 매핑 불필요

action_mapping:
  file_write: ["Write", "Edit"]
  file_delete: ["Bash"]
  code_execute: ["Bash"]
  network_access: ["WebFetch", "WebSearch"]
  user_interact: ["AskUserQuestion"]
  agent_delegate: ["Agent"]
```

---

### 디렉토리 구조 설계

```
C:\Users\a0102\output\플러그인\  (PLUGIN_DIR)
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   ├── setup/
│   │   └── SKILL.md
│   ├── normalize/
│   │   └── SKILL.md
│   ├── generate-xlsx/
│   │   └── SKILL.md
│   └── help/
│       └── SKILL.md
├── agents/
│   ├── explorer/
│   │   ├── AGENT.md
│   │   └── agentcard.yaml
│   ├── normalizer/
│   │   ├── AGENT.md
│   │   ├── agentcard.yaml
│   │   └── tools.yaml
│   ├── cluster-analyst/
│   │   ├── AGENT.md
│   │   ├── agentcard.yaml
│   │   └── tools.yaml
│   └── report-writer/
│       ├── AGENT.md
│       ├── agentcard.yaml
│       └── tools.yaml
├── gateway/
│   ├── install.yaml
│   └── runtime-mapping.yaml
├── commands/
│   ├── setup.md
│   ├── normalize.md
│   ├── generate-xlsx.md
│   └── help.md
├── resources/
│   ├── guides/
│   │   ├── combine-prompt.md
│   │   ├── call-subagent.md
│   │   └── office/
│   │       └── xlsx-build-guide.md
│   ├── templates/
│   │   └── office/
│   │       └── xlsx-builder-SKILL.md
│   └── samples/
│       └── office/
│           └── xlsx-build-sample.py
├── .claude/agents/        (Step 4-A 자동 생성)
├── .cursor/agents/        (Step 4-A 자동 생성)
├── .codex/agents/         (Step 4-A 자동 생성)
├── .antigravity/agents/   (Step 4-A 자동 생성)
├── .gitignore
├── README.md
├── AGENTS.md              (Phase 4 생성)
├── CLAUDE.md              (Phase 4 생성)
└── output/
    ├── team-plan-vendor-master-normalizer.md
    ├── requirements.md
    └── develop-plan.md
```

---

## 개발 계획

### 개발 순서 (순차)

| 순번 | 단계 | 파일/디렉토리 | 예상 소요 | 검증 방법 |
|:---:|------|--------------|----------|----------|
| 1 | 플러그인 스켈레톤 | `.claude-plugin/`, `.gitignore` | 5분 | 파일 존재 확인 |
| 2 | Gateway 설정 | `gateway/install.yaml`, `gateway/runtime-mapping.yaml` | 5분 | YAML 구조 확인 |
| 3 | 공유자원 복사 | `resources/` | 5분 | 파일 존재 확인 |
| 4 | 에이전트 개발 | `agents/explorer/`, `agents/normalizer/`, `agents/cluster-analyst/`, `agents/report-writer/` | 20분 | AGENT.md + agentcard.yaml 쌍 확인 |
| 5 | 런타임 어댑터 | `.claude/`, `.cursor/`, `.codex/`, `.antigravity/` | 10분 | 4런타임 × 4에이전트 = 16파일 확인 |
| 6 | 스킬 개발 | `skills/setup/`, `skills/normalize/`, `skills/generate-xlsx/`, `skills/help/` | 20분 | Frontmatter + 에이전트 호출 규칙 확인 |
| 7 | commands 진입점 | `commands/` | 5분 | 4개 파일 존재 확인 |
| 8 | README.md | `README.md` | 5분 | 필수 6섹션 확인 |
| 9 | AGENTS.md / CLAUDE.md | Phase 4 | 5분 | 파일 존재 확인 |
| 10 | 최종 검증 | 전체 검증 체크리스트 | 5분 | 체크리스트 통과 |

### 병렬 가능 단계
- 순번 4의 4개 에이전트 개발은 병렬 가능

### 공유 자원 활용 계획
- `combine-prompt.md`: normalize/generate-xlsx 스킬의 에이전트 호출 시 프롬프트 조립에 활용
- `call-subagent.md`: 서브 에이전트 호출 규칙 강제
- `xlsx-build-guide.md`: report-writer 에이전트가 xlsx 빌드 시 참조
- `xlsx-builder-SKILL.md`: generate-xlsx 스킬 작성 시 참조 (1단계 패턴)
- `xlsx-build-sample.py`: report-writer 에이전트가 빌드 스크립트 작성 시 참조

### Python 라이브러리
| 라이브러리 | 버전 | 용도 |
|-----------|------|------|
| openpyxl | 3.1+ | xlsx 읽기/쓰기 |
| difflib | 내장 | 거래처명 유사도 계산 |

### 환경 변수 (.env)
커스텀 도구 없으므로 `.env` 불필요 (Claude Code 내장 LLM 사용).

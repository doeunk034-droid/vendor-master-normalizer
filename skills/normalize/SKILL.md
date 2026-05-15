---
name: normalize
description: 거래처 마스터 표준화 메인 워크플로우 (탐색→정규화→클러스터링)
type: orchestrator
user-invocable: true
---

# Normalize

[NORMALIZE 스킬 활성화]

## 목표

거래처 마스터 엑셀 파일을 입력받아 LLM 정규화, 신뢰도 스코어링, 유사도 클러스터링을
순차적으로 수행하고 결과를 저장함. 완료 후 generate-xlsx 스킬 전환 여부를 사용자에게 확인함.

## 활성화 조건

다음 키워드 감지 시 자동 활성화:
- "거래처 정규화", "거래처 표준화", "마스터 데이터 정제", "거래처명 정리"

또는 `/vendor-master-normalizer:normalize` 명령 호출 시.

## 작업 환경 변수 로드

`{PLUGIN_DIR}/AGENTS.md` 파일에서 `## 플러그인 변수 설정` 섹션의 환경변수 로딩.  
로딩 실패 시 사용자에게 `/vendor-master-normalizer:setup` 스킬을 먼저 수행하라고 안내하고 종료.

## 에이전트 호출 규칙

### 에이전트 FQN

| 에이전트 | FQN |
|----------|-----|
| explorer | `vendor-master-normalizer:explorer:explorer` |
| normalizer | `vendor-master-normalizer:normalizer:normalizer` |
| cluster-analyst | `vendor-master-normalizer:cluster-analyst:cluster-analyst` |

### 프롬프트 조립

- `{PLUGIN_DIR}/resources/guides/combine-prompt.md`에 따라 AGENT.md + agentcard.yaml + tools.yaml 합치기
- `Agent(subagent_type=FQN, model=tier_mapping 결과, prompt=조립된 프롬프트)` 호출
- tier → 모델 매핑은 `{PLUGIN_DIR}/gateway/runtime-mapping.yaml` 참조

### 서브 에이전트 호출

워크플로우 단계에 `Agent: {agent-name}`이 명시된 경우,
메인 에이전트는 해당 단계를 직접 수행하지 않고, `{PLUGIN_DIR}/resources/guides/call-subagent.md`에 따라 서브 에이전트 호출.

## 진행상황 업데이트 및 재개

`{PLUGIN_DIR}/AGENTS.md`에 각 Phase 완료 시 `normalize: {완료된 Phase}` 형식으로 저장. 최종 완료 시 'Done'으로 표기.
```
## 워크플로우 진행상황
- normalize: Phase2
```
진행상황 정보가 있는 경우 마지막 완료 단계 이후부터 자동 재개.

## 워크플로우

### Phase 0: 입력 수집

AskUserQuestion으로 다음 정보 수집:
1. 거래처 마스터 엑셀 파일 절대 경로 (필수)
2. 신뢰도 임계치 (선택, 기본값 0.80, 범위 0.0~1.0)

입력값을 로컬 변수에 저장:
- `{INPUT_FILE}`: 엑셀 파일 절대 경로
- `{THRESHOLD}`: 신뢰도 임계치 (기본 0.80)

### Phase 1: 탐색·파싱 → Agent: explorer

- **TASK**: 거래처 마스터 엑셀 파일을 파싱하여 거래처명·사업자번호 컬럼을 탐지하고 구조화 JSON 저장
- **EXPECTED OUTCOME**: `{PLUGIN_DIR}/output/.temp/parsed_data.json` 생성 (전체 데이터 포함)
- **MUST DO**: 거래처명 컬럼 탐지 확인, 표기 변이 패턴 통계 수집, 전체 데이터 파싱
- **MUST NOT DO**: 거래처명 정규화 금지, 직접 변환 금지
- **CONTEXT**: 입력 파일 = `{INPUT_FILE}`, 출력 = `{PLUGIN_DIR}/output/.temp/parsed_data.json`

### Phase 2: 정규화 → Agent: normalizer

- **TASK**: parsed_data.json의 각 거래처명을 표준형으로 변환하고 신뢰도 스코어 부여, 검토 큐 분리
- **EXPECTED OUTCOME**: `{PLUGIN_DIR}/output/.temp/normalized_data.json` 생성 (자동변환/검토필요 구분)
- **MUST DO**: 모든 거래처명 변환 시도, 신뢰도 0.0~1.0 범위 준수, 임계치 미달 항목 검토필요 표시
- **MUST NOT DO**: 클러스터링 수행 금지, xlsx 생성 금지
- **CONTEXT**: 입력 = `{PLUGIN_DIR}/output/.temp/parsed_data.json`, 임계치 = `{THRESHOLD}`, 출력 = `{PLUGIN_DIR}/output/.temp/normalized_data.json`

### Phase 3: 클러스터링 → Agent: cluster-analyst

- **TASK**: 표준형 거래처명 유사도와 사업자번호 기반으로 중복·오등록 후보 클러스터링
- **EXPECTED OUTCOME**: `{PLUGIN_DIR}/output/.temp/cluster_data.json` 생성 (클러스터별 멤버 목록 + 대표명 제안)
- **MUST DO**: difflib 유사도 계산(임계치 0.85), 사업자번호 동일 시 강제 클러스터링, 대표명 제안
- **MUST NOT DO**: 거래처명 재정규화 금지, xlsx 생성 금지
- **CONTEXT**: 입력1 = `{PLUGIN_DIR}/output/.temp/parsed_data.json`, 입력2 = `{PLUGIN_DIR}/output/.temp/normalized_data.json`, 출력 = `{PLUGIN_DIR}/output/.temp/cluster_data.json`

### Phase 4: 결과 확인 및 전환 결정

다음 요약을 사용자에게 보고:
- 자동변환: N건 / 검토필요: M건 / 클러스터: K그룹

AskUserQuestion으로 xlsx 수정 요청서 생성 여부 확인:
- "예" → generate-xlsx 스킬로 전환
- "아니오" → 현재 상태 저장 후 완료

## 완료 조건

- [ ] parsed_data.json 생성 완료
- [ ] normalized_data.json 생성 완료
- [ ] cluster_data.json 생성 완료
- [ ] 결과 요약 사용자 보고 완료

## 상태 정리

완료 시 임시 파일(.temp/)은 generate-xlsx 완료 후 삭제 (현재는 유지).

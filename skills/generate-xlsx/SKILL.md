---
name: generate-xlsx
description: 거래처 마스터 수정 요청서 xlsx 생성 (정규화+클러스터+수정요청서 3시트)
type: orchestrator
user-invocable: true
---

# Generate XLSX

[GENERATE-XLSX 스킬 활성화]

## 목표

정규화 결과(normalized_data.json)와 클러스터 데이터(cluster_data.json)를 받아
3시트(정규화/클러스터/수정요청서) 구성의 xlsx 수정 요청서를 자동 생성함.

## 활성화 조건

- 슬래시 명령: `/vendor-master-normalizer:generate-xlsx`
- 자연어: "엑셀 만들어", "수정 요청서 생성", "xlsx 빌드"
- normalize 스킬 Phase 4에서 "예" 선택 시 자동 전환

## 작업 환경 변수 로드

`{PLUGIN_DIR}/AGENTS.md` 파일에서 `## 플러그인 변수 설정` 섹션의 환경변수 로딩.  
로딩 실패 시 사용자에게 `/vendor-master-normalizer:setup` 스킬을 먼저 수행하라고 안내하고 종료.

## 에이전트 호출 규칙

### 에이전트 FQN

| 에이전트 | FQN |
|----------|-----|
| report-writer | `vendor-master-normalizer:report-writer:report-writer` |

### 프롬프트 조립

- `{PLUGIN_DIR}/resources/guides/combine-prompt.md`에 따라 AGENT.md + agentcard.yaml + tools.yaml 합치기
- `Agent(subagent_type=FQN, model=tier_mapping 결과, prompt=조립된 프롬프트)` 호출
- tier → 모델 매핑은 `{PLUGIN_DIR}/gateway/runtime-mapping.yaml` 참조

### 서브 에이전트 호출

워크플로우 단계에 `Agent: {agent-name}`이 명시된 경우,
메인 에이전트는 해당 단계를 직접 수행하지 않고, `{PLUGIN_DIR}/resources/guides/call-subagent.md`에 따라 서브 에이전트 호출.

## 진행상황 업데이트 및 재개

`{PLUGIN_DIR}/AGENTS.md`에 각 Phase 완료 시 `generate-xlsx: {완료된 Phase}` 형식으로 저장. 최종 완료 시 'Done'으로 표기.
```
## 워크플로우 진행상황
- generate-xlsx: Phase1
```
진행상황 정보가 있는 경우 마지막 완료 단계 이후부터 자동 재개.

## 워크플로우

### Phase 1: 입력 확인

다음 파일 존재 확인:
- `{PLUGIN_DIR}/output/.temp/normalized_data.json`
- `{PLUGIN_DIR}/output/.temp/cluster_data.json`

파일이 없으면 `/vendor-master-normalizer:normalize`를 먼저 실행하라고 안내하고 종료.

### Phase 2: xlsx 빌드 → Agent: report-writer

- **TASK**: normalized_data.json + cluster_data.json 기반으로 3시트 xlsx 수정 요청서 생성
- **EXPECTED OUTCOME**: `{PLUGIN_DIR}/output/vendor-master-correction-YYYYMMDD.xlsx` 생성 (3시트: 정규화/클러스터/수정요청서)
- **MUST DO**: xlsx-build-guide.md 4절 9개 규칙 전체 준수, 한글 폰트(맑은 고딕) 명시, 파일 크기 0바이트 초과 검증, 실패 시 최대 3회 재시도
- **MUST NOT DO**: 데이터 정규화 재수행 금지, 클러스터 재계산 금지, 외부 xlsx 변환 스킬 호출 금지
- **CONTEXT**: 입력1 = `{PLUGIN_DIR}/output/.temp/normalized_data.json`, 입력2 = `{PLUGIN_DIR}/output/.temp/cluster_data.json`, xlsx-build-guide = `{PLUGIN_DIR}/resources/guides/office/xlsx-build-guide.md`, 출력 = `{PLUGIN_DIR}/output/vendor-master-correction-YYYYMMDD.xlsx`

### Phase 3: 파일 검증 및 완료 보고

- 파일 존재 및 크기 확인 (실패 시 재시도 ≤ 3회)
- 완료 보고: 파일 절대 경로, 파일 크기, 3시트 구성 확인
- AskUserQuestion으로 임시 파일(.temp/) 정리 여부 확인

## 완료 조건

- [ ] vendor-master-correction-YYYYMMDD.xlsx 파일 생성
- [ ] 3시트(정규화, 클러스터, 수정요청서) 모두 존재
- [ ] 파일 크기 0바이트 초과
- [ ] 사용자에게 파일 경로 보고 완료

## 상태 정리

임시 파일(.temp/) 삭제 여부를 사용자에게 확인 후 처리.

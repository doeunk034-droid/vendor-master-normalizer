---
name: setup
description: vendor-master-normalizer 플러그인 초기 설정 (Python 확인, openpyxl 설치)
type: setup
user-invocable: true
---

# Setup

[SETUP 활성화]

## 목표

vendor-master-normalizer 플러그인의 런타임 의존성(openpyxl)을 설치하고
Python 환경을 확인하여 플러그인 실행 준비 완료 상태로 만듦.

## 활성화 조건

사용자가 `/vendor-master-normalizer:setup` 호출 시 또는 "vendor-master-normalizer 설치/설정" 키워드 감지 시.

## 작업 환경 변수 로드

`{PLUGIN_DIR}/AGENTS.md` 파일에서 `## 플러그인 변수 설정` 섹션의 환경변수 로딩. 로딩 실패 시에도 계속 진행.

## 진행상황 업데이트 및 재개

`{PLUGIN_DIR}/AGENTS.md`에 각 Phase 완료 시 `setup: {완료된 Phase}` 형식으로 저장. 최종 완료 시 'Done'으로 표기.
```
## 워크플로우 진행상황
- setup: Phase2
```
진행상황 정보가 있는 경우 마지막 완료 단계 이후부터 자동 재개.

## 워크플로우

### Phase 0: 환경변수 확인

`{PLUGIN_DIR}/AGENTS.md`에 `PLUGIN_DIR`, `DMAP_PLUGIN_DIR`, `AI_RUNTIME` 변수가 설정되어 있는지 확인.
미설정 시 현재 실행 중인 디렉토리를 `PLUGIN_DIR`로 저장.
AI Runtime이 Claude Code인 경우 `{PLUGIN_DIR}/CLAUDE.md` 파일에 아래 내용 저장:
```
@AGENTS.md
```

### Phase 1: Python 환경 확인

- `python --version` 실행하여 Python ≥ 3.10 여부 확인
- Python이 없거나 3.10 미만이면 python.org 설치 안내 후 중단

### Phase 2: 의존성 설치

`{PLUGIN_DIR}/gateway/install.yaml` 읽어 `runtime_dependencies` 항목 추출.
각 항목의 `check` 명령 먼저 실행하여 이미 설치된 경우 건너뜀.
미설치 시 `install` 명령 실행.

### Phase 3: 출력 디렉토리 생성

`{PLUGIN_DIR}/output/.temp/` 디렉토리가 없으면 생성.

### Phase 4: 완료 보고

설치 완료 패키지 목록과 환경 상태를 사용자에게 보고.
다음 사용 방법 안내:
- `/vendor-master-normalizer:normalize` — 거래처 마스터 표준화
- `/vendor-master-normalizer:generate-xlsx` — 수정 요청서 xlsx 생성
- `/vendor-master-normalizer:help` — 전체 사용 안내

## 문제 해결

| 증상 | 해결 |
|------|------|
| `pip install openpyxl` 실패 | Python 3.10+ 확인, `pip install -U pip` 후 재시도 |
| Python 버전 미달 | python.org에서 Python 3.10+ 설치 후 재실행 |
| output/.temp 생성 실패 | 플러그인 디렉토리 쓰기 권한 확인 |

## 완료 조건

- [ ] Python ≥ 3.10 확인
- [ ] openpyxl 설치 완료
- [ ] output/.temp/ 디렉토리 존재
- [ ] AGENTS.md 환경변수 설정 완료

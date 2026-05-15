## 플러그인 변수 설정
- AI_RUNTIME: Claude Code
- DMAP_PLUGIN_DIR: C:\Users\a0102\plugins\dmap
- PLUGIN_DIR: C:\Users\a0102\output\플러그인
- PLUGIN_NAME: vendor-master-normalizer

---

## 에이전트 구성

| 에이전트 | 티어 | FQN | 역할 |
|---------|------|-----|------|
| explorer | LOW | `vendor-master-normalizer:explorer:explorer` | 엑셀 탐색·파싱, 컬럼 탐지 |
| normalizer | MEDIUM | `vendor-master-normalizer:normalizer:normalizer` | LLM 거래처명 정규화, 신뢰도 스코어링 |
| cluster-analyst | MEDIUM | `vendor-master-normalizer:cluster-analyst:cluster-analyst` | difflib 유사도 클러스터링 |
| report-writer | LOW | `vendor-master-normalizer:report-writer:report-writer` | xlsx 수정 요청서 빌드 |

---

## 스킬 목록

| 스킬 | 유형 | 명령 | 설명 |
|------|------|------|------|
| setup | Setup | `/vendor-master-normalizer:setup` | Python 확인, openpyxl 설치 |
| normalize | Orchestrator | `/vendor-master-normalizer:normalize` | 거래처 마스터 표준화 메인 워크플로우 |
| generate-xlsx | Orchestrator | `/vendor-master-normalizer:generate-xlsx` | 수정 요청서 xlsx 3시트 생성 |
| help | Help | `/vendor-master-normalizer:help` | 사용 안내 즉시 출력 |

---

## 워크플로우 진행상황

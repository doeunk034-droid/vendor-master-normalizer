---
name: help
description: vendor-master-normalizer 플러그인 사용 안내 (명령 목록·자동 라우팅·기본 플로우)
type: help
user-invocable: true
---

# Help

[HELP 활성화]

## 목표

사용자 도움말 제공.

## 활성화 조건

사용자가 `/vendor-master-normalizer:help` 호출 시 또는 "vendor-master-normalizer 도움말", "vendor-master-normalizer 뭘 할 수 있어" 키워드 감지 시.

## 사용 안내

**중요: 추가적인 파일 탐색이나 에이전트 위임 없이, 아래 내용을 즉시 사용자에게 출력하세요.**

### 명령어

| 명령 | 설명 |
|------|------|
| `/vendor-master-normalizer:setup` | 플러그인 초기 설정 (Python 확인, openpyxl 설치) |
| `/vendor-master-normalizer:normalize` | 거래처 마스터 표준화 (탐색→정규화→클러스터링) |
| `/vendor-master-normalizer:generate-xlsx` | 수정 요청서 xlsx 생성 (3시트) |
| `/vendor-master-normalizer:help` | 사용 안내 (이 화면) |

`@{skill-name}`으로 Skill 직접 호출 가능.

### 자동 라우팅 (키워드 감지)

- "거래처 정규화", "거래처 표준화", "마스터 데이터 정제" → `/vendor-master-normalizer:normalize`
- "엑셀 만들어", "수정 요청서 생성", "xlsx 빌드" → `/vendor-master-normalizer:generate-xlsx`
- "설치", "설정", "setup" → `/vendor-master-normalizer:setup`

### Quick Guide

1. **최초 1회**: `/vendor-master-normalizer:setup` — Python 확인, openpyxl 설치
2. **표준화 수행**: `/vendor-master-normalizer:normalize` — 엑셀 파일 경로 입력 → 정규화·클러스터링 자동 수행
3. **보고서 생성**: `/vendor-master-normalizer:generate-xlsx` — normalize 완료 후 xlsx 수정 요청서 자동 생성

### 산출물 디렉토리 구조

```
output/
├── .temp/
│   ├── parsed_data.json          # 탐색·파싱 결과
│   ├── normalized_data.json      # 정규화 결과 (자동변환/검토필요 구분)
│   └── cluster_data.json         # 유사도 클러스터링 결과
└── vendor-master-correction-YYYYMMDD.xlsx  # 최종 수정 요청서 (3시트)
```

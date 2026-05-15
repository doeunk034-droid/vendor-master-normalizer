# vendor-master-normalizer

거래처 마스터 표기 점검 시간을 **주당 4~6시간 → 30분**으로 단축하는 LLM 기반 거래처명 표준화 플러그인.

---

## 개요

ERP에서 내보낸 거래처 마스터 엑셀 파일을 입력받아 다음을 자동 수행함:

| 기능 | 설명 |
|------|------|
| 거래처명 정규화 | ㈜/주식회사/공백/특수문자 등 표기 변이를 LLM으로 표준형 변환 + 신뢰도 스코어(0~1) 부여 |
| 검토 큐 분리 | 신뢰도 임계치(기본 0.80) 미달 항목을 수동 검토 대기 큐로 분리 |
| 유사 거래처 클러스터링 | 이름 유사도(difflib) + 사업자번호 기반 중복·오등록 후보 그룹핑 |
| 수정 요청서 생성 | 정규화 결과 + 클러스터 리포트 + 수정 요청서 3시트 xlsx 자동 출력 |

---

## 설치

### 1. 플러그인 등록

```bash
claude plugin marketplace add C:\Users\a0102\output\플러그인
claude plugin install vendor-master-normalizer
```

### 2. 초기 설정 실행

```
/vendor-master-normalizer:setup
```

setup 스킬이 자동으로 다음을 수행함:
- Python ≥ 3.10 설치 여부 확인
- openpyxl 설치 (`pip install openpyxl`)
- output/.temp/ 디렉토리 생성

---

## 업그레이드

```bash
# 로컬 마켓플레이스 업데이트
claude plugin marketplace update vendor-master-normalizer
claude plugin install vendor-master-normalizer

# 새 의존성이 추가된 경우 setup 재실행
/vendor-master-normalizer:setup
```

---

## 사용법

### 명령어

| 명령 | 설명 |
|------|------|
| `/vendor-master-normalizer:setup` | 플러그인 초기 설정 (최초 1회 실행) |
| `/vendor-master-normalizer:normalize` | 거래처 마스터 표준화 (탐색→정규화→클러스터링) |
| `/vendor-master-normalizer:generate-xlsx` | 수정 요청서 xlsx 생성 (3시트) |
| `/vendor-master-normalizer:help` | 사용 안내 |

### 기본 사용 흐름

```
1. /vendor-master-normalizer:setup
   → Python, openpyxl 설치 확인

2. /vendor-master-normalizer:normalize
   → 엑셀 파일 경로 입력 (예: C:\data\vendor_master.xlsx)
   → 신뢰도 임계치 입력 (기본값 0.80)
   → 자동: 탐색 → 정규화 → 클러스터링 → 결과 요약

3. /vendor-master-normalizer:generate-xlsx
   → xlsx 수정 요청서 자동 생성
   → 출력: output/vendor-master-correction-YYYYMMDD.xlsx
```

### 자동 라우팅

- "거래처 정규화", "거래처 표준화" → normalize 자동 실행
- "수정 요청서 만들어", "xlsx 생성" → generate-xlsx 자동 실행

---

## 요구사항

| 항목 | 버전 |
|------|------|
| Python | 3.10 이상 |
| openpyxl | 3.1 이상 (setup 자동 설치) |
| Claude Code | 최신 버전 |

- ERP 직접 연동 없음 (엑셀 파일 기반)
- 외부 API 키 불필요 (Claude Code 내장 LLM 사용)

---

## 라이선스

MIT

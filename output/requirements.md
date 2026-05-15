# 요구사항 정의서 — vendor-master-normalizer

## 기본 정보
- 플러그인명: vendor-master-normalizer
- 목표: 거래처 마스터 표기 점검 시간을 주당 4~6시간에서 30분으로 단축
- 대상 도메인: 재경/회계 업무 자동화
- 대상 사용자: 재경팀 인턴 (한솔피엔에스)

---

## 기능 요구사항

### FR-01. 거래처명 정규화
- 입력: 거래처 마스터 엑셀 파일 (ERP export)
- 처리: LLM 기반 표기 변이(㈜/주식회사/공백/특수문자) → 표준형 변환
- 출력: 원문 + 표준형 + 신뢰도 스코어(0.0~1.0)
- 신뢰도 임계치: 기본 0.80 (사용자 설정 가능)
- 임계치 미달 항목: 수동 검토 큐로 분리

### FR-02. 유사 거래처 클러스터링
- 처리: 이름 유사도 + 사업자번호(있는 경우) 기반 중복·오등록 후보 그룹핑
- 출력: 클러스터 ID + 그룹 내 거래처 목록 + 대표명 제안

### FR-03. 수정 요청서 생성 (xlsx)
- Sheet 1 "정규화": 원문 / 표준형 / 신뢰도 / 상태(자동변환/검토필요)
- Sheet 2 "클러스터": 클러스터 ID / 유사 거래처 목록 / 대표명 제안
- Sheet 3 "수정요청서": 정식 수정 요청 양식 (근거 자동 포함)

---

## 비기능 요구사항

### NFR-01. 입력 유연성
- 엑셀 컬럼 구조를 동적으로 탐지하여 처리
- 거래처명 컬럼은 필수, 사업자번호 컬럼은 선택

### NFR-02. 보안
- 거래처명은 Claude Code 내부에서 처리 (외부 별도 전송 없음)

### NFR-03. 언어 및 인터페이스
- 한국어 인터페이스

---

## 제약 사항
- ERP 직접 연동 없음 (엑셀 파일 기반)
- ERP DB 직접 수정 없음 (수정 요청서 산출만)
- 인턴 권한 내 완결

---

## 기술 스택
- Python 3.10+
- openpyxl (xlsx 읽기/쓰기)
- difflib / 유사도 계산 (Python 내장)
- Claude Code 내장 LLM (별도 API 키 불필요)

---

## 수집된 사용자 답변

| 항목 | 답변 |
|------|------|
| 입력 컬럼 구조 | 유연하게 처리 (동적 탐지) |
| 외부 LLM API 허용 | OK (Claude Code 내부 처리) |
| 플러그인 owner | 한솔 |

---

## 공유자원

| 자원 유형 | 자원명 | 자원 경로 |
|----------|--------|------------|
| 가이드 | combine-prompt | C:\Users\a0102\plugins\dmap\resources\guides\combine-prompt.md |
| 가이드 | call-subagent | C:\Users\a0102\plugins\dmap\resources\guides\call-subagent.md |
| 가이드 | xlsx-build-guide | C:\Users\a0102\plugins\dmap\resources\guides\office\xlsx-build-guide.md |
| 템플릿 | xlsx-builder-SKILL | C:\Users\a0102\plugins\dmap\resources\templates\office\xlsx-builder-SKILL.md |
| 샘플 | xlsx-build-sample | C:\Users\a0102\plugins\dmap\resources\samples\office\xlsx-build-sample.py |

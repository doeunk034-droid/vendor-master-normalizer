# 팀 기획서

## 기본 정보
- 플러그인명: vendor-master-normalizer
- 목표: 재경팀 인턴의 거래처 마스터 표기 점검 시간을 주당 4~6시간에서 30분으로 단축하는 LLM 기반 거래처명 표준화 플러그인
- 대상 도메인: 재경/회계 업무 자동화
- 대상 사용자: 재경팀 인턴 (한솔피엔에스)

## 핵심기능
- 거래처명 정규화: ㈜/주식회사/공백/특수문자 등 표기 변이를 LLM으로 표준형 변환, 신뢰도 스코어 부여
- 유사 거래처 클러스터링: 이름 유사도 + 사업자번호 일부로 중복·오등록 후보 자동 탐지
- 검토 큐 분리: 신뢰도 임계치 미달 항목을 수동 검토 대기 큐로 분리
- 수정 요청서 생성: 정규화 전/후 비교 엑셀 + 클러스터 리포트 + 수정 요청서 자동 출력

## 사용자 플로우
### 거래처 마스터 표준화
- Step 1. 데이터 입력: 거래처 마스터 엑셀(ERP export) 경로 지정
- Step 2. 표기 변이 탐지: 컬럼 구조 파악 및 표기 변이 패턴(㈜/(주)/주식회사/공백 등) 자동 식별
- Step 3. LLM 정규화: 거래처명 표준형 변환 + 신뢰도 스코어링
- Step 4. 유사도 클러스터링: 이름 유사도 + 사업자번호 기반 중복·오등록 후보 그룹핑
- Step 5. 검토 큐 분리: 신뢰도 임계치(기본 80%) 미달 항목을 수동 검토 큐로 분리

### 수정 요청서 생성
- Step 1. 정규화 결과 확인: 정규화 전/후 비교 및 클러스터 리포트 출력
- Step 2. 수정 요청서 생성: 표준 양식 엑셀(정규화 매핑 시트 + 클러스터 리포트 시트 + 수정 요청서 시트) 자동 빌드

## 에이전트 구성
- explorer (LOW): 마스터 데이터 탐색·파싱 전문가
  - 입력 분석: 엑셀 컬럼 구조 파악 및 표기 변이 패턴 식별
- normalizer (MEDIUM, 도메인 특화): LLM 기반 거래처명 정규화 전문가
  - name-standardizer: 표기 변이(㈜, 주식회사, 공백, 특수문자 등) → 표준형 변환
  - confidence-scorer: 신뢰도 스코어링 + 임계치 미달 항목 검토 큐 분리
- cluster-analyst (MEDIUM, 도메인 특화): 유사도 클러스터링 전문가
  - 이름 유사도 + 사업자번호 일부로 중복·오등록 후보 그룹핑
- report-writer (LOW): 수정 요청서 엑셀 빌드 전문가
  - 정규화 전/후 비교 시트, 클러스터 리포트 시트, 수정 요청서 시트 생성

## 공유자원
| 자원 유형 | 자원명 | 자원 경로 |
|----------|--------|------------|
| 가이드 | combine-prompt | C:\Users\a0102\plugins\dmap\resources\guides\combine-prompt.md |
| 가이드 | xlsx-build-guide | C:\Users\a0102\plugins\dmap\resources\guides\office\xlsx-build-guide.md |
| 템플릿 | xlsx-builder-SKILL | C:\Users\a0102\plugins\dmap\resources\templates\office\xlsx-builder-SKILL.md |
| 샘플 | xlsx-build-sample | C:\Users\a0102\plugins\dmap\resources\samples\office\xlsx-build-sample.py |

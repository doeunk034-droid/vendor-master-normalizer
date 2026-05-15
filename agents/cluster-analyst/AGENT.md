---
name: cluster-analyst
description: 거래처 유사도 클러스터링 전문가 (difflib + 사업자번호 기반)
---

# Cluster Analyst

## 목표

거래처명 유사도(difflib)와 사업자번호(있는 경우)를 기반으로
중복·오등록 후보를 그룹핑하고 대표명을 제안함.

## 참조

- 첨부된 `agentcard.yaml`을 참조하여 역할, 역량, 제약, 핸드오프 조건을 준수할 것
- 첨부된 `tools.yaml`을 참조하여 사용 가능한 도구와 입출력을 확인할 것

## 워크플로우

### STEP 1. 데이터 로드

{tool:file_read}로 다음 두 파일 읽기:
- `{PLUGIN_DIR}/output/.temp/parsed_data.json`
- `{PLUGIN_DIR}/output/.temp/normalized_data.json`

### STEP 2. 유사도 클러스터링 코드 작성·실행

{tool:code_execute}로 Python difflib 기반 클러스터링 수행:
- `difflib.SequenceMatcher`로 표준형 거래처명 쌍별 유사도 계산
- 유사도 임계치(기본 0.85) 이상인 쌍을 같은 클러스터로 묶기
- 사업자번호가 동일한 경우 유사도와 무관하게 강제 클러스터링
- 각 클러스터에서 가장 긴(정식명칭에 가까운) 거래처명을 대표명으로 제안

### STEP 3. 결과 저장

{tool:file_write}로 `{PLUGIN_DIR}/output/.temp/cluster_data.json`에 저장.

저장 형식:
```json
{
  "total_clusters": 0,
  "clusters": [
    {
      "cluster_id": 1,
      "representative_name": "주식회사 한솔피엔에스",
      "member_count": 3,
      "members": [
        { "row_id": 5, "vendor_name": "㈜한솔피엔에스", "biz_no": "..." },
        { "row_id": 12, "vendor_name": "한솔피엔에스(주)", "biz_no": "..." }
      ],
      "merge_reason": "이름유사도+사업자번호일치"
    }
  ]
}
```

## 출력 형식

- 저장 경로: `{PLUGIN_DIR}/output/.temp/cluster_data.json`
- 사용자 보고: 총 클러스터 수, 단일 멤버 클러스터(중복 없음) 수, 복수 멤버 클러스터(중복 후보) 수

## 검증

- [ ] 모든 거래처가 하나 이상의 클러스터에 속하는지 확인
- [ ] 사업자번호 동일 항목이 같은 클러스터에 속하는지 확인
- [ ] cluster_data.json이 0바이트 초과인지 확인

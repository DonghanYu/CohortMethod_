# CohortMethod_: "argument is of length zero" 오류 조치

OHDSI 비교효과연구 패키지(스켈레톤 기반 연구 패키지, 패키지명 `HIRA`)의 `R/CohortMethod.R`에서 분석 중 종종 생기는 아래 오류를 막도록 보완한 파일입니다.

```
argument is of length zero
```

## 원인

`createTcos()`가 `inst/settings/TcosOfInterest.csv`에서 비교쌍(target–comparator)별 결과·공변량 ID를 읽을 때, 해당 칸이 비어 있거나(NA, 빈 문자열) 그 비교쌍의 행이 아예 없으면(음성대조군 파일에만 있는 쌍 등) 길이 0인 값으로 `if` 조건을 판정하거나 `strsplit(...)[[1]]`을 꺼내다가 멈춥니다.

## 수정 내용

- `parseIdList()`를 추가해 세미콜론(`;`)으로 구분된 ID를 숫자 벡터로 바꾸고, 값이 없으면 `c()`를 돌려줍니다.
- `outcomeIds`, `excludedCovariateConceptIds`, `includedCovariateConceptIds` 세 곳 모두 이 함수로 읽습니다.
- `1;2;`, `10; 20`처럼 끝에 구분자가 있거나 공백이 섞여도 처리합니다.

## 사용 방법

1. 연구 패키지의 `R/CohortMethod.R`을 이 저장소의 `CohortMethod.R`로 바꿉니다.
2. 패키지를 다시 빌드·설치한 뒤 분석을 재실행합니다.

관련 보완: 선호점수 밀도 계산 오류는 [Export_.R](https://github.com/DonghanYu/Export_.R) 저장소에 있습니다.

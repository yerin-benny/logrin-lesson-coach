# 초등 국어·사회 성취기준 데이터 v1

이 묶음은 Gemini API 기반 **초등교사용 성취기준 기반 수업설계 웹앱**에서 바로 사용할 수 있도록 만든 데이터입니다.

## 포함 파일

- `elementary_korean_standards_v1.json`
- `elementary_korean_standards_v1.ts`
- `elementary_social_standards_v1.json`
- `elementary_social_standards_v1.ts`
- `all_elementary_standards_v1.json`
- `all_elementary_standards_v1.ts`

`all_elementary_standards_v1.*`에는 기존 수학 데이터와 이번 국어·사회 데이터를 함께 병합했습니다.

## 생성 기준

- 국어: 교육부 고시 제2022-33호 `[별책 5] 국어과 교육과정`
- 사회: 교육부 고시 제2022-33호 `[별책 7] 사회과 교육과정`

## 데이터 개수

- 국어: 87개
- 사회: 49개
- 수학 포함 전체: 257개

## 주요 필드

```ts
subject
schoolLevel
gradeBand
grades
area
domain // 사회 일부 항목
areaCode
contentElement
code
standard
explanation
considerations
keywords
lessonDesignPoint
assessmentPoint
possibleMisconceptions
source
```

## Cursor에서 쓰는 방법

Next.js 프로젝트라면 아래처럼 넣으면 됩니다.

```txt
data/
  elementary_korean_standards_v1.ts
  elementary_social_standards_v1.ts
  all_elementary_standards_v1.ts
```

수업설계 웹앱을 국어·수학·사회 통합형으로 만들 예정이면 `all_elementary_standards_v1.ts`를 쓰는 것이 가장 편합니다.

## 검색 로직 추천

1. `subject`로 교과를 먼저 거릅니다.
2. `grades` 또는 `gradeBand`로 학년군을 맞춥니다.
3. `area`, `domain`, `contentElement`, `keywords`, `standard`, `lessonDesignPoint`에서 단원명·수업 주제 키워드를 검색합니다.
4. 관련도 높은 성취기준 1~3개를 추천합니다.
5. 선택된 성취기준을 Gemini 프롬프트에 넣어 지도안을 생성합니다.

## 주의

- `standard`, `explanation`, `considerations`는 PDF 원문 추출 기반입니다.
- `lessonDesignPoint`, `assessmentPoint`, `possibleMisconceptions`, `keywords`는 웹앱 활용을 위해 보강한 필드입니다.
- 실제 배포 전에는 사용자가 자주 입력하는 단원명과 교과서 단원명을 기준으로 키워드를 추가 보정하면 검색 정확도가 더 좋아집니다.

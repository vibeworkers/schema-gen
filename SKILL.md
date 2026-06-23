---
name: schema-gen
description: >
  URL, 첨부 파일, 또는 붙여넣은 콘텐츠를 입력받아 schema.org JSON-LD 구조화 데이터(스키마)를
  생성하는 도구. 지원 타입: Article, BlogPosting, FAQPage, HowTo, BreadcrumbList.
  콘텐츠를 분석해 적합한 타입을 자동 판정하며, 근거 요소가 없는 타입은 생성하지 않는다.
  AI 검색(ChatGPT·Perplexity·Google AI 개요·Gemini·Claude) 인용 최적화를 목적으로 하고
  필수 필드 누락을 검증한다.
  Use when the user says "schema-gen", "스키마 생성", "JSON-LD 생성", "구조화 데이터 생성",
  "FAQPage 스키마", "Article 스키마", "HowTo 스키마", "BreadcrumbList", "schema markup",
  or provides a URL / attaches a file / pastes content and asks to generate structured data.
---

# schema-gen 스킬 (Desktop 버전)

URL · 첨부 파일 · 붙여넣은 콘텐츠를 파악해 schema.org JSON-LD 구조화 데이터를 생성한다.
**스크립트를 사용하지 않으며, 이 문서의 지침에 따라 직접 분석·생성·검증한다.**

## 사용법

대화에서 아래 중 한 가지 방식으로 입력하면 된다.

- **URL**: `https://example.com/post 스키마 만들어줘`
- **파일 첨부**: 콘텐츠 파일(.md/.html/.txt 등)을 첨부하고 "스키마 생성"이라고 요청
- **본문 붙여넣기**: 글 본문을 붙여넣고 "스키마 만들어줘"라고 요청

옵션(자연어로 함께 전달):
- **타입 지정**: "FAQ랑 HowTo만" → 해당 타입만 생성 (미지정 시 자동 판정)
  - 타입: Article · BlogPosting · FAQPage · HowTo · BreadcrumbList
- **파일로 받기**: "json 파일로 줘" → 다운로드 가능한 .json 파일로 제공

> Desktop 환경에서는 사용자 PC의 로컬 파일 경로(`/Users/...`)에 직접 접근할 수 없다. 파일은 **첨부**하거나 본문을 **붙여넣어** 전달한다.

## 지원 스키마 타입

| 타입 | schema.org @type | 언제 생성하나 |
|------|-----------------|--------------|
| Article | Article | 저자·발행일이 있는 정보성 글 |
| BlogPosting | BlogPosting | 블로그 콘텐츠(Article의 하위, 함께 생성) |
| FAQPage | FAQPage | 진짜 FAQ(자주 묻는 질문)가 있을 때만 |
| HowTo | HowTo | 명시적 순서 단계가 적혀 있을 때만 |
| BreadcrumbList | BreadcrumbList | URL 경로·내비게이션 계층이 파악될 때 |

---

## 실행 절차

### 1단계 — 입력 로드

- **URL인 경우**: 웹에서 페이지를 가져온다. 본문 텍스트, 제목(H1), 소제목(H2/H3 구조), 기존 메타 정보(title·description·author·발행일·OG), FAQ 질문-답변, 단계(step), URL 경로 계층을 추출한다.
  - **빈 HTML/JS 렌더링 경고**: 본문이 비어 있거나 메뉴만 반환되면, "JS 렌더링 사이트라 본문 추출이 제한됨 — 파일 첨부 또는 본문 붙여넣기를 권장"한다고 안내하고, 추출된 범위 내에서만 생성한다.
- **첨부 파일·붙여넣은 콘텐츠인 경우**: 전달된 내용을 직접 분석한다.
  - 마크다운에 YAML frontmatter(title·keywords·author·permalink·featured_image 등)가 있으면 가장 정확한 소스로 우선 사용한다.
  - HTML이면 title·meta·H태그·본문을 파싱한다.
  - 도메인/URL을 알 수 없으면 `url`·`@id`·`image`는 플레이스홀더로 두고, 사용자에게 정식 URL을 물어 보강한다.

### 2단계 — 타입 판정

- **대원칙 — 없는 요소는 만들지 않는다**: 각 스키마 타입은 그 근거 요소가 **콘텐츠에 실제로 존재할 때만** 생성한다. 없으면 해당 타입을 통째로 **제외**한다(빈 스키마·플레이스홀더 타입을 만들지 않는다). 억지로 끼워 맞추면 콘텐츠 불일치(스팸)가 된다.
- 타입이 지정되면 그 타입(들)만 생성한다. 단 근거 요소가 없으면 생성하지 않고 그 사실을 보고한다.
- 미지정이면 콘텐츠를 분석해 자동 판정한다. **판정 규칙**:
  - **FAQPage** — **진짜 FAQ**가 있을 때만. 기준: "자주 묻는 질문 / FAQ / Q&A" 섹션이 있거나, 일반 독자에게 **일반화 가능한** 질문에 직접 답하는 구조일 때. ⚠️ **인터뷰 문답·후기·대담**처럼 특정 인물/사례에 묶인 Q&A는 FAQ가 아니므로 만들지 않고 Article 본문으로 둔다.
  - **HowTo** — **명시적 순서 단계**(1단계/2단계… 또는 번호 매긴 절차)가 실제로 적혀 있을 때만. 추론한 암묵적 단계로는 만들지 않는다.
  - **Article + BlogPosting** — 저자·발행일이 있는 본문 글일 때 둘 다 생성(기본). 하나만 원하면 타입을 지정. 본문 글이 아니면(목록·랜딩 등) 생성하지 않는다.
  - **BreadcrumbList** — URL 경로·사이트 계층이 파악될 때만.
- 자동 판정 결과를 생성 전에 한 줄로 보고한다. **생성 타입과 제외 타입·이유를 함께 보고한다.** 예: `판정: BlogPosting + Article + BreadcrumbList / 제외: FAQPage(인터뷰 문답)·HowTo(명시적 단계 없음)`
- 적합한 타입이 하나도 없으면 사용자에게 "어떤 타입을 생성할지" 되묻는다.

### 3단계 — 필드 추출·생성

각 타입별 템플릿(아래)에 맞춰 추출한 값을 채운다.

**원칙**
- **추정 금지**: 콘텐츠에 없는 값을 지어내지 않는다. 없으면 필드를 생략하거나, 사용자 입력이 필요하면 `"TODO: 확인 필요"`로 표시하고 별도 안내한다.
- **URL 절대경로**: `url`·`image`·`@id`는 가능하면 절대 URL. URL 입력이면 그 도메인 기준. 첨부/붙여넣기로 도메인 미상이면 플레이스홀더 후 사용자에게 확인.
- **날짜**: ISO 8601(`YYYY-MM-DD`). `dateModified`는 모르면 생략한다.
- **언어**: 한국어 콘텐츠는 `inLanguage: "ko-KR"`.
- **HTML 이스케이프**: answer/text의 따옴표·특수문자는 JSON 유효하게 escape한다.

### 4단계 — 검증

생성 후 체크리스트로 자체 검증하고 통과 여부를 표로 보고한다.

| 타입 | 필수 필드 |
|------|----------|
| Article / BlogPosting | `@context`·`@type`·`headline`(≤110자)·`author`(@type 포함)·`datePublished`·`publisher`(name+logo) |
| FAQPage | `mainEntity` 배열, 각 `Question.name` + `acceptedAnswer.Answer.text` (Q ≥ 2개) |
| HowTo | `name`·`step` 배열, 각 `HowToStep.text` (step ≥ 2개). `totalTime`은 ISO 8601 duration |
| BreadcrumbList | `itemListElement` 배열, 각 `ListItem.position`(1부터)·`name`·`item`(URL) |

- JSON 문법 유효성(괄호·쉼표·escape)을 점검한다.
- `headline` 110자 초과·position 누락·answer 빈 값 등은 FAIL로 표기하고 수정한다.

### 5단계 — 출력

- 타입별 JSON-LD를 ```json 코드블록으로 출력한다. 복수 타입이면 각각 분리하거나 `@graph` 배열로 묶는 옵션을 제시한다.
- 페이지 `<head>`에 `<script type="application/ld+json">…</script>`로 삽입하라는 안내를 덧붙인다.
- 사용자가 "파일로"를 요청하면 다운로드 가능한 `.json` 파일로 제공한다.

---

## 타입별 템플릿

### Article / BlogPosting

```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "글 제목 (110자 이내)",
  "description": "요약 설명",
  "image": "https://example.com/featured.jpg",
  "author": { "@type": "Person", "name": "저자명", "url": "https://example.com/author" },
  "publisher": {
    "@type": "Organization",
    "name": "발행 주체",
    "logo": { "@type": "ImageObject", "url": "https://example.com/logo.png" }
  },
  "datePublished": "2026-06-14",
  "dateModified": "2026-06-14",
  "mainEntityOfPage": { "@type": "WebPage", "@id": "https://example.com/post" },
  "inLanguage": "ko-KR"
}
```
> 자동 판정 시 Article과 BlogPosting을 둘 다 생성한다(동일 필드, `@type`만 다름). 하나만 지정 가능. author가 조직 단위면 author `@type: "Organization"`.

### FAQPage

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    { "@type": "Question", "name": "질문 1?",
      "acceptedAnswer": { "@type": "Answer", "text": "답변 1" } },
    { "@type": "Question", "name": "질문 2?",
      "acceptedAnswer": { "@type": "Answer", "text": "답변 2" } }
  ]
}
```
> 본문에 실제 존재하는 **진짜 FAQ**만 사용한다. 인터뷰 문답·후기 Q&A는 만들지 않는다.

### HowTo

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "가이드 제목",
  "description": "가이드 개요",
  "totalTime": "PT30M",
  "step": [
    { "@type": "HowToStep", "name": "1단계", "text": "첫 단계 설명", "image": "https://example.com/step1.jpg" },
    { "@type": "HowToStep", "name": "2단계", "text": "둘째 단계 설명" }
  ]
}
```
> `image`·`totalTime`은 콘텐츠에 단서가 있을 때만. step `name`은 소제목, `text`는 해당 단계 본문.

### BreadcrumbList

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "홈", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "블로그", "item": "https://example.com/blog" },
    { "@type": "ListItem", "position": 3, "name": "글 제목", "item": "https://example.com/blog/post" }
  ]
}
```
> URL 경로 세그먼트 또는 사이트 내비게이션 계층에서 도출. 마지막 항목이 현재 페이지.

---

## 주의 사항 (산출물에 명시)

- **리치 결과 ≠ AI 인용**: Google은 FAQPage 리치 결과를 정부·의료 사이트로 제한(2023)했고 HowTo 리치 결과는 사실상 폐지했다. 검색 결과에 특수 표시가 안 될 수 있다. **그러나 JSON-LD는 ChatGPT·Perplexity·Google AI 개요 등 AI 검색이 콘텐츠를 이해·인용하는 데 여전히 유효하다.** 본 스킬의 목적은 후자다.
- **한 페이지 다중 스키마**: Article(또는 BlogPosting) + FAQPage + HowTo + BreadcrumbList를 한 페이지에 함께 넣을 수 있다. `@graph` 배열로 묶거나 개별 `<script>`로 병렬 삽입한다.
- **Article + BlogPosting 중복 주의**: 기본 동작은 둘 다 생성·출력하지만(검토·선택 편의), BlogPosting은 Article의 하위 타입이라 **실제 페이지에는 하나만** 삽입한다.
- **콘텐츠와 불일치 금지**: 페이지에 보이지 않는 내용을 스키마에만 넣으면 스팸으로 간주된다. 본문에 존재하는 정보만 구조화한다.

## 성공 기준 / 오류 처리

| 상황 | 성공 기준 |
|------|----------|
| 출력만 | 판정·제외 보고 + 타입별 유효 JSON-LD + 검증 표 |
| 파일 요청 | 위 + 다운로드 가능한 .json 제공 |

| 오류 | 대응 |
|------|------|
| URL 본문 추출 실패(JS 렌더링) | 경고 후 파일 첨부/붙여넣기 권장, 추출 범위 내 생성 |
| 도메인/URL 미상 | url·@id·image 플레이스홀더 후 사용자에게 확인 |
| 적합 타입 없음 | 사용자에게 타입 지정 요청 |
| 필수 필드 누락 | 플레이스홀더 표시 + 확인 안내, FAIL 명시 |

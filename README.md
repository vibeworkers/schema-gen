# schema-gen (Desktop 버전)

URL · 첨부 파일 · 붙여넣은 콘텐츠에서 schema.org JSON-LD 구조화 데이터를 생성하는 순수 프롬프트 스킬. Claude Desktop / claude.ai용.

## 사용법

대화에서 다음 중 하나로 입력:
- **URL**: `https://example.com/post 스키마 만들어줘`
- **파일 첨부** 후 "스키마 생성"
- **본문 붙여넣기** 후 "스키마 만들어줘"

옵션(자연어): 타입 지정("FAQ랑 HowTo만"), 파일로 받기("json 파일로 줘")

## 지원 타입

Article · BlogPosting · FAQPage · HowTo · BreadcrumbList

## Claude Code 버전과의 차이

| 항목 | Claude Code | Desktop(이 버전) |
|------|------------|-----------------|
| 입력 | URL + 로컬 파일 경로 | URL + 첨부/붙여넣기 (로컬 경로 불가) |
| 출력 저장 | `--save` 로컬 경로 | "파일로" 요청 시 다운로드 .json |

## 핵심 원칙

- **없는 요소는 만들지 않는다** — 근거 요소가 없는 타입은 통째로 제외(빈 스키마 금지)
- FAQPage는 **진짜 FAQ**일 때만 (인터뷰·후기 Q&A 제외)
- HowTo는 **명시적 번호 단계**가 있을 때만
- 추정 금지 — 본문에 없는 값은 TODO로 표시

## 설치

설정 → Capabilities → Skills → 스킬 업로드 → `schema-gen-desktop.zip`

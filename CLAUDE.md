# LLM Wiki Schema

이 파일은 LLM이 위키를 유지관리하는 방법을 정의하는 스키마 문서입니다.

## 디렉토리 구조

```
llm-wiki/
├── raw/                 # 원본 소스 (불변, LLM이 수정하지 않음)
│   └── assets/          # 다운로드된 이미지 파일
├── wiki/                # LLM이 생성/관리하는 위키 페이지
│   ├── sources/         # 소스별 요약 페이지
│   ├── entities/        # 엔티티(인물, 조직 등) 페이지
│   ├── concepts/        # 개념/주제 페이지
│   ├── syntheses/       # 종합 분석, 비교, 연구 결과
│   ├── index.md         # 콘텐츠 카탈로그 (모든 페이지 목록)
│   └── log.md           # 시간순 작업 기록
└── CLAUDE.md            # 이 파일 (스키마 설정)
```

## 페이지 형식

모든 위키 페이지는 YAML frontmatter를 포함합니다:

```yaml
---
title: 페이지 제목
type: source | entity | concept | synthesis
tags: [관련태그]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [관련 소스 파일 경로]
---
```

## 워크플로우

### Ingest (소스 수집)

1. 사용자가 `raw/` 디렉토리에 새 소스를 추가합니다.
2. LLM이 소스를 읽고 핵심 내용을 사용자와 논의합니다.
3. `wiki/sources/`에 요약 페이지를 생성합니다.
4. 관련 엔티티/개념 페이지를 업데이트하거나 새로 생성합니다.
5. `wiki/index.md`를 업데이트합니다.
6. `wiki/log.md`에 항목을 추가합니다.

### Query (질의)

1. 사용자가 질문합니다.
2. LLM이 `wiki/index.md`에서 관련 페이지를 찾습니다.
3. 관련 페이지를 읽고 답변을 종합합니다.
4. 유용한 답변은 `wiki/syntheses/`에 새 페이지로 저장할 수 있습니다.

### Lint (유지보수)

주기적으로 위키 상태를 점검합니다:
- 페이지 간 모순 확인
- 새로운 소스에 의해 대체된 오래된 정보 확인
- 인바운드 링크가 없는 고아 페이지 확인
- 언급되었지만 자체 페이지가 없는 중요 개념 확인
- 누락된 교차 참조 확인
- 웹 검색으로 채울 수 있는 정보 공백 확인

## 교차 참조 규칙

- 위키 내부 링크는 Obsidian의 `[[wikilink]]` 형식을 사용합니다.
- 새 페이지 생성 시 관련 기존 페이지에서 새 페이지로의 링크를 추가합니다.
- 기존 페이지 업데이트 시 새로운 교차 참조가 필요한지 확인합니다.

## 로그 형식

`wiki/log.md`의 각 항목은 다음 형식을 따릅니다:

```markdown
## [YYYY-MM-DD] action | 제목
- 수행한 작업 요약
- 업데이트된 페이지 목록
```

action 종류: `ingest`, `query`, `lint`, `update`

---
name: opensource-doc
description: Use when you need to understand or share an unfamiliar open source tool/library encountered during a PoC — researches its GitHub repository (README, docs, examples, releases) and produces a standalone, self-contained HTML technical document in a clean docs-site style, written as a step-by-step Korean tutorial for team sharing.
---

# 오픈소스 기술 문서 생성 (HTML)

## 개요

PoC에서 마주친, 내가 다 알지 못하는 오픈소스를 **GitHub 리포지토리 리서치**를 근거로
분석해, 팀이 함께 읽을 수 있는 **독립 실행 HTML 기술 문서**(까끔한 문서 사이트 스타일,
단계적 한국어 튜토리얼 톤)로 만든다. 핵심 가치는 "이 오픈소스를 우리 PoC에 쓸 수 있는가"
판단을 돕는 것이다.

핵심 원칙: **정확성·명료성·간결성(3C). 모르면 지어내지 않고, 확인된 것만 단정한다.**

## 입력

- 대상 오픈소스의 GitHub 리포(`https://github.com/<org>/<repo>` 또는 `org/repo`).
- (선택) PoC 맥락: 우리가 풀려는 문제, 관심 기능. 있으면 "PoC 적용 포인트"가 날카로워진다.

리포가 모호하면 추정하지 말고 사용자에게 확인한다.

## 워크플로우 (5단계)

1. **리서치** — `references/github-research.md` 절차로 README·`docs/`·`examples/`·소스 구조·
   최신 release·라이선스를 수집한다. (`gh` CLI → raw.githubusercontent → WebFetch 순, GitHub 한정)
2. **구조화** — `references/doc-structure.md` 섹션 골격(개요 → 핵심 개념 → 아키텍처 →
   빠른 시작 → 기능별 사용법 → **PoC 적용 포인트** → 참고)에 수집 내용을 배치한다.
3. **HTML 생성** — `references/html-template.html` 셸을 복제해 채운다. 좌측 TOC와 본문
   `<section id>`를 일치시키고, 표기는 `references/style-guide.md`를 따른다. 외부 의존 없이
   더블클릭으로 열리는 단일 `.html` 로 저장한다(기본 파일명: `<repo>-기술문서.html`).
4. **자체 평가** — 아래 체크리스트로 정확성·출처·코드 가정을 점검하고 미확인 항목은 콜아웃 처리.
5. **검수 안내** — 산출 파일 경로를 알리고, 버전·미확인 항목을 사용자에게 확인 요청한다.

## 자체 평가 체크리스트

- [ ] 한 줄 정의·빠른 시작 코드가 리포(README/examples) 근거를 가지는가
- [ ] 버전/라이선스를 확인하고 배지로 표기했는가
- [ ] 확인 못 한 내용을 "문서 미확인/추정" 콜아웃으로 명시했는가
- [ ] TOC ↔ 본문 `<section id>` 가 1:1로 맞는가
- [ ] PoC 적용 포인트(장점·한계·대안·검증 가설)가 채워졌는가
- [ ] `doc-footer` 에 출처(URL·경로·release 태그)를 남겼는가

## 참고 파일

- `references/github-research.md` — GitHub 리포 리서치 절차·도구·정확성 규칙
- `references/doc-structure.md` — 오픈소스 문서 섹션 골격
- `references/html-template.html` — 독립 실행 HTML 셸(내장 CSS, 좌측 TOC)
- `references/style-guide.md` — 한국어 기술 문서 표기 규칙
- `assets/example.html` — 완성 예시 1개

## 흔한 실수

- 리포를 안 읽고 일반 지식으로 단정 → 반드시 리서치 먼저.
- TOC와 섹션 id 불일치 → 링크가 깨진다.
- 코드 특수문자 미이스케이프(`<`,`>`,`&`) → 본문이 깨진다.
- "PoC 적용 포인트"를 비워둠 → 이 문서의 핵심 가치가 사라진다.

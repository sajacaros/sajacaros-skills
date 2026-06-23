---
name: poc-doc
description: Use when you have run or are documenting a proof-of-concept (PoC) and need to write it up for the team — captures the goal, hypotheses, architecture, the open source stack used, key implementation, measured results, and the adopt/hold decision into a standalone, self-contained HTML technical document in a clean docs-site style (Korean).
---

# PoC 기술 문서 생성 (HTML)

## 개요

진행한 PoC(개념 검증)를 팀이 함께 읽을 수 있는 **독립 실행 HTML 기술 문서**(까끔한 문서
사이트 스타일)로 정리한다. "무엇을 왜 검증했고, 어떤 오픈소스로 어떻게 만들었으며, 결과와
의사결정이 무엇인지"를 결론부터 빠르게 전달하는 것이 목표다.

핵심 원칙: **결론을 먼저. 가설↔결과를 1:1로. 모르는 값은 묻고, 비면 "미측정"으로 명시.**

## 입력

- PoC 맥락(사용자 입력): 목표/가설, 사용한 오픈소스·스택, 아키텍처, 핵심 구현, 측정 결과, 결론.
- (선택) 코드·설정·로그·수치. 누락 항목이 있으면 추정하지 말고 사용자에게 질문한다.

## 워크플로우 (5단계)

1. **정보 수집** — `references/doc-structure.md` 섹션별로 사용자에게서 내용을 받는다. 빈
   항목은 질문으로 채우고, 끝내 없으면 "미측정/해당 없음"으로 표기한다.
2. **구조화** — 섹션 골격(개요 → 목표·가설 → 아키텍처 → 사용 스택 → 구현 핵심 →
   실험·결과 → 결론·의사결정 → 한계·다음 단계)에 배치한다. 결론 미리보기를 개요에 둔다.
3. **HTML 생성** — `references/html-template.html` 셸을 복제해 채운다. 좌측 TOC와 본문
   `<section id>`를 일치시키고, 표기는 `references/style-guide.md`를 따른다. 단일 `.html`로
   저장한다(기본 파일명: `<poc-이름>-PoC문서.html`).
4. **자체 평가** — 아래 체크리스트로 점검한다.
5. **검수 안내** — 산출 파일 경로를 알리고 미확정·미측정 항목을 사용자에게 확인 요청한다.

## 사용 오픈소스 연계

PoC에 등장하는 개별 오픈소스의 깊은 설명은 이 문서에 욱여넣지 말고 `opensource-doc`
스킬로 별도 문서를 만들어 "사용 기술 스택" 표에서 링크한다(관심사 분리).

## 자체 평가 체크리스트

- [ ] 개요에 결론(권고)이 미리 보이는가
- [ ] 가설마다 합격 기준과 결과가 1:1로 대응되는가
- [ ] 사용 오픈소스가 표(이름·역할·버전·이유)로 정리됐는가
- [ ] 측정 방법과 수치가 결과 섹션에 있는가(없으면 "미측정" 명시)
- [ ] TOC ↔ 본문 `<section id>` 가 1:1로 맞는가
- [ ] 한계·다음 단계(후속 액션)가 있는가

## 참고 파일

- `references/doc-structure.md` — PoC 문서 섹션 골격
- `references/html-template.html` — 독립 실행 HTML 셸(내장 CSS, 좌측 TOC)
- `references/style-guide.md` — 한국어 기술 문서 표기 규칙
- `assets/example.html` — 완성 예시 1개

## 흔한 실수

- 결론을 맨 끝에만 둠 → 보고용 독자가 못 찾는다. 개요에 미리보기를 둔다.
- 가설과 결과가 따로 놂 → "검증했다"는 말뿐. 기준·수치로 대응시킨다.
- 오픈소스 설명을 PoC 문서에 길게 욱여넣음 → `opensource-doc`로 분리·링크.
- 코드 특수문자 미이스케이프(`<`,`>`,`&`) → 본문이 깨진다.

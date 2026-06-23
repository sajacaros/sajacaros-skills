# HTML 기술 문서 스킬 모음

PoC를 진행할 때 마주치는 **오픈소스**와 **PoC 자체**를, 팀이 함께 읽을 수 있는
**독립 실행 HTML 기술 문서**(까끔한 문서 사이트 스타일)로 만들어 주는 Claude 스킬 두 개.

[junh0328/playground 의 블로그 스킬](https://github.com/junh0328/playground/tree/main/content/skills/my-skill-playground)
구조(`SKILL.md` + `references/` + `assets/`)를 참고했고, 산출물 톤은
[schooldevops/ontology-tutorials](https://github.com/schooldevops/ontology-tutorials)
같은 단계적 한국어 튜토리얼을 지향한다.

## 스킬 목록

| 스킬 | 용도 | 정보 출처 |
|------|------|-----------|
| [`opensource-doc`](skills/opensource-doc) | 잘 모르는 오픈소스를 분석한 기술 문서 | **GitHub 리포 리서치**(README·docs·examples·releases) |
| [`poc-doc`](skills/poc-doc) | 진행한 PoC를 정리한 기술 문서 | 사용자 입력(목표·가설·결과·결정) |

두 스킬은 독립적으로 동작하며, 동일한 HTML 셸/스타일을 각자 복제해 시각 일관성을 맞춘다.
`poc-doc` 의 "사용 스택" 표에서 각 오픈소스를 `opensource-doc` 문서로 링크해 함께 쓸 수 있다.

## 산출물 특징

- 외부 의존성 없는 **단일 `.html`** — 더블클릭으로 열림.
- 좌측 고정 **TOC**, 읽기 편한 타이포, 코드 블록 강조, 표·콜아웃·다이어그램.
- 완성 예시: [`opensource-doc/assets/example.html`](skills/opensource-doc/assets/example.html),
  [`poc-doc/assets/example.html`](skills/poc-doc/assets/example.html).

## 설치 (사용 환경에 복사)

이 리포의 스킬을 쓰려면 `skills/` 하위 디렉토리를 Claude 스킬 경로에 복사한다.

```bash
# 개인(글로벌) 스킬로 설치
cp -r skills/opensource-doc skills/poc-doc ~/.claude/skills/

# 또는 특정 프로젝트에서만 쓰려면 그 프로젝트의 .claude/skills/ 로 복사
cp -r skills/opensource-doc skills/poc-doc <프로젝트>/.claude/skills/
```

이 리포 자체에서 바로 테스트할 수 있도록 `.claude/skills/` 에도 같은 스킬이 포함돼 있다.

## 디렉토리 구조

```
skills/
├── opensource-doc/
│   ├── SKILL.md
│   ├── references/  (html-template.html, style-guide.md, doc-structure.md, github-research.md)
│   └── assets/example.html
└── poc-doc/
    ├── SKILL.md
    ├── references/  (html-template.html, style-guide.md, doc-structure.md)
    └── assets/example.html
```

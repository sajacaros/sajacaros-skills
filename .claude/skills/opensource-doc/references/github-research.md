# GitHub 리포지토리 리서치 가이드

오픈소스 기술 문서의 1차 출처는 **공식 문서 웹페이지가 아니라 GitHub 리포지토리**다.
README·소스·예제·릴리스를 직접 읽어 정확한 내용을 모은 뒤 문서를 작성한다.

## 입력
- 사용자가 리포 URL(`https://github.com/<org>/<repo>`) 또는 `org/repo` 를 제공한다.
- URL 이 모호하면(동명 프로젝트 등) 사용자에게 확인한다. 임의 추정 금지.

## 수집 순서 (위에서부터)
1. **README** — 한 줄 정의, 핵심 기능, 빠른 시작, 배지(라이선스/버전).
2. **`docs/` 디렉토리** — 개념·아키텍처·가이드.
3. **`examples/` · `samples/`** — 실제 동작 코드 패턴(코드 예시의 1차 소스).
4. **소스 디렉토리 구조** — 주요 모듈/패키지로 아키텍처 추론.
5. **최신 release / `CHANGELOG`** — 버전, 최근 변경, 안정성 신호.
6. **`LICENSE`** — 라이선스 종류.

## 수집 도구 (가능한 것부터)
- `gh` CLI 가 있으면 우선 사용:
  - `gh repo view <org>/<repo>` — 개요·설명·스타·라이선스
  - `gh api repos/<org>/<repo>/contents/<path>` — 파일/디렉토리 목록
  - `gh release list -R <org>/<repo>` / `gh api repos/<org>/<repo>/releases/latest`
- `gh` 가 없으면 raw 파일을 직접 가져온다:
  - `https://raw.githubusercontent.com/<org>/<repo>/<branch>/README.md` (`main` → 없으면 `master`)
- 위가 안 되면 WebFetch 로 리포/파일 페이지를 읽되, **GitHub 도메인 한정**.

## 정확성 규칙
- 확인된 사실만 단정한다. 못 본 내용은 "문서 미확인/추정" 으로 표기한다.
- 버전에 민감한 명령·API 는 **어떤 release/branch 기준인지** 함께 기록한다.
- 코드 예시는 가능하면 리포에서 실제로 본 것을 사용하고, 변형했으면 변형했다고 밝힌다.
- 모든 사실 진술의 근거(파일 경로·URL·태그)를 문서 `doc-footer` 출처에 남긴다.

## 산출 전 체크
- [ ] 한 줄 정의를 README 근거로 쓸 수 있는가
- [ ] 빠른 시작 코드가 실제 예제/README 에서 왔는가
- [ ] 버전/라이선스를 확인했는가
- [ ] 확인 못 한 항목을 콜아웃으로 명시했는가

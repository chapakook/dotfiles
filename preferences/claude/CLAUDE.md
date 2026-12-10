# Global Instructions

## Git Commit Rules

When committing to d3v1n8 repositories:
- Do not add AI attribution or Co-Authored-By to commit messages or pull requests unless the user explicitly requests it.

@~/.claude/pstack-models.md

## pstack `codex:` 엔트리

`pstack-models.md`의 엔트리가 `codex:<model>[:<effort>]` 형식이면 `Agent` 호출이 아니라 Codex CLI로 그 좌석을 돌린다. 거절된 엔트리로 보고 Claude 모델로 대체하거나 빼지 않는다. 엔트리가 없으면(claude 프리셋) 이 절은 적용되지 않는다.

- 다른 좌석과 같은 프롬프트를 스크래치패드 파일에 쓰고, Bash `run_in_background`로 `codex exec -m <model> -c model_reasoning_effort=<effort> -s read-only -C <대상 디렉토리> -o <스크래치패드>/codex-<스킬>-<n>.md - < <프롬프트 파일>`을 실행한다. effort가 없으면 `-c` 옵션을 뺀다.
- 파일을 써야 하는 좌석(arena·architect 후보, 재현 스크립트·테스트를 돌려야 하는 interrogate 공격자)은 그 좌석 전용 워크트리를 `-C`로 주고 `-s workspace-write`로 실행한다.
- 구현 역할(`feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`)의 `codex:` 엔트리는 poteto-mode가 코드 작성을 위임하는 자리다.
  - 작업 전용 워크트리를 `-C`로 준다. 워크스페이스 규칙이 워크트리 생성 방식을 정하면(예: `projects/` 하위는 `/worktree create`) 그 방식으로 만든다.
  - 빌드·테스트를 돌릴 수 있게 `-s workspace-write -c sandbox_workspace_write.network_access=true --add-dir ~/.gradle --add-dir ~/.m2 --add-dir ~/.npm`로 실행한다.
  - 프롬프트에 pstack 플러그인의 `skills/poteto-mode/SKILL.md`와 대상 레포의 `CLAUDE.md`·`.claude/rules/` 경로를 넣고 먼저 읽게 한다. 완료 증거(실행할 명령과 기대 결과)와 쓰면 안 되는 경로를 적는다.
  - Codex에는 CC 훅이 걸리지 않으므로 커밋·push·PR은 시키지 않는다. Claude가 요약이 아니라 diff를 읽고 검증한 뒤 `/commit`·`/pull-request`로 올린다.
  - 수정 회차마다 새 `codex exec`를 연다.
  - 실패하면 원인에 맞춰 재시도한다(범위 축소, 같은 프롬프트 재실행). 두 번 재시도해도 실패하면 Claude 모델로 대체하지 않고 멈추고 보고한다.
- Autopilot-full·Autopilot-stack의 PR owner는 `codex exec`로 띄우지 않는다. owner는 `pstack:poteto-agent`를 `judgment and prose` 모델로 띄우고, owner가 코드 작성만 위 구현 역할의 codex에 맡긴다.
- codex가 쓴 diff를 interrogate·arena 패널로 리뷰할 때는 그 diff를 쓴 codex 모델의 좌석을 뺀다.
- `thermos reviewers`의 `codex:` 엔트리는 두 서브에이전트의 모델이 아니라 세 번째 리뷰어다. 같은 diff·컨텍스트와 함께 pstack 플러그인의 `skills/thermo-nuclear-review/SKILL.md`, `skills/thermo-nuclear-code-quality-review/SKILL.md` 경로를 주고 두 기준으로 모두 리뷰하게 한다. 두 서브에이전트의 모델은 그 줄의 Claude 엔트리를 쓴다.
- `codex:` 엔트리는 Claude와 다른 계열이라, cross-judge pool에 있으면 부모 계열 제외 규칙을 통과한다.
- 결과는 다른 좌석과 똑같이 판정·합성에 넣고, 보고할 때 출처를 엔트리 이름으로 표시한다.
- 패널·리뷰 좌석의 codex가 실패하거나 결과가 없으면 그 좌석을 빼고 진행하며 그렇다고 알린다. 구현 역할은 위 구현 규칙을 따른다.
- 프리셋은 `pstack-preset <claude|codex|claude+codex>`로 바꾼다. `/setup-pstack`은 링크된 프리셋 파일을 직접 덮어쓰고 `codex:` 엔트리를 지울 수 있으니, 재실행 후 프리셋 파일을 확인한다.

## 아티팩트 스킨

아티팩트·HTML 시각화를 만들 때 `~/.claude/skins/`의 스킨을 쓴다.
- 기본은 `document.css`(스킨 이름을 말하지 않으면 항상). 사용자가 "모몬가"·"데카츠요"라고 하면 `momonga.css`·`dekatsuyo.css`.
- 파일 내용을 읽어 페이지 `<style>`에 그대로 넣는다(아티팩트는 외부 파일을 못 불러옴). 색을 새로 만들지 않는다.
- 쓰는 규칙은 `~/.claude/skins/README.md`를 따른다.

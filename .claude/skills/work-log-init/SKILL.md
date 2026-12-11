---
name: work-log-init
description: "Use this skill to turn the work log on in a repository, refresh it, or turn it off: it adds the work log convention block to AGENTS.md and installs the commit gate and session-start hooks for Claude Code and Codex. Triggered by \"work-log-init\", \"work log init\", \"set up work log\", \"install work log hooks\", \"reinstall hooks\", \"remove work log\", \"work log 설정\", \"work log 켜줘\", \"work log 훅 설치\", \"훅 다시 설치\", \"work log 해제\", \"work log 꺼줘\". The work log is opt-in: spec-create and spec-upgrade do not install it."
---

# work-log-init

저장소에 work log를 켠다. work log는 두 부분이다. 작업 단위마다 `_sdd/work_log/<yyyy-mm-dd>.md`에 항목을 남긴다는 규약(`AGENTS.md`의 `SDD-WORKLOG` 마커 블록)과, 그 규약을 실행 층에서 지키게 하는 훅 2개다. `worklog-gate.sh`는 오늘 로그에 미커밋 변경이 없으면 세션의 첫 `git commit`을 막고, `worklog-context.sh`는 세션 시작 때 오늘 로그 상태를 알린다.

work log는 선택 사항이다. `spec-create`와 `spec-upgrade`는 이것을 설치하지 않으며, 이 스킬을 부를 때만 설치된다. 규약과 훅은 항상 함께 설치하고 함께 해제한다. 규약만 있으면 기록이 모델 재량이 되어 빠지고, 훅만 있으면 무엇을 왜 쓰는지 모른 채 커밋이 막힌다.

## Acceptance Criteria

> 종료 전 `Final Check`대로 점검한다.

- [ ] AC1: 요청을 `호출 범위`로 정했다.
- [ ] AC2: 설치·갱신이면 `AGENTS.md`에 `SDD-WORKLOG` 블록이 `references/worklog-harness-block.md`와 글자 그대로 한 번만 있고, 훅이 `references/hook-installation.md`의 `Verification and Report`대로 검증됐다.
- [ ] AC3: 해제면 `SDD-WORKLOG` 블록, 두 runtime의 work log 훅 등록, 두 스크립트가 남아 있지 않고, `_sdd/work_log/`의 기록과 사용자의 다른 설정은 그대로다.
- [ ] AC4: runtime별 결과와 사용자에게 남은 조치를 보고했다.

## 설치·갱신

다시 실행해도 결과가 같다. 블록과 훅 등록이 겹쳐 쌓이지 않는다.

### 1. 규약 블록

`references/worklog-harness-block.md`를 **Read**하고 `SDD-WORKLOG:START`~`SDD-WORKLOG:END`를 **글자 그대로 복사**한다(상단 관리용 주석만 제외). 블록 안의 `<…>`는 나중에 work log 항목을 쓸 때 채우는 자리이므로 치환하지 않는다. 기억이나 이 본문으로 재구성하지 않는다.

`AGENTS.md`에 아래 규칙으로 병합한다. 블록 밖 원문은 보존한다.

- **`SDD-WORKLOG` 블록이 있음** → 그 블록만 교체한다.
- **블록이 없고 `SDD-HARNESS:END` 줄이 있음** → 그 줄 바로 뒤에 빈 줄 하나를 두고 블록을 넣는다.
- **블록도 `SDD-HARNESS` 마커도 없음** → 파일 끝에 덧붙인다.
- **`AGENTS.md`가 없음** → 블록만으로 파일을 만들고, SDD 하네스가 없다는 것과 하네스는 `spec-create`가 만든다는 것을 보고한다.
- **예전 하네스**: `SDD-HARNESS` 블록 안에 `## 5. 작업 기록 (work log)` 절이 있으면 그 절을 하네스 블록에서 지운 뒤 `SDD-WORKLOG` 블록을 넣는다. 같은 규약이 두 번 남지 않게 한다.

`CLAUDE.md`가 `AGENTS.md`를 `@AGENTS.md`로 import하지 않으면 Claude Code는 이 규약을 읽지 못한다. 이 스킬은 `CLAUDE.md`를 고치지 않고 그 사실만 보고한다.

### 2. 훅

`references/hook-installation.md`를 **Read**하고 `Trigger and Inputs`부터 `Verification and Report`까지 전부 적용한다. hook event·matcher·settings merge·runtime definition·trust 계약을 기억이나 이 본문으로 재구성하지 않는다.

## 해제

- `AGENTS.md`에서 `SDD-WORKLOG` 블록을 지운다. 예전 하네스 블록 안에 `## 5. 작업 기록 (work log)` 절이 남아 있으면 그것도 지운다. 그 밖의 원문은 보존한다.
- `.claude/settings.json`과 `.codex/hooks.json` 각각에서, `command`가 `.claude/hooks/worklog-gate.sh` 또는 `.claude/hooks/worklog-context.sh`를 포함하는 handler만 지운다. 같은 group의 다른 handler는 원래 event와 matcher에 그대로 둔다. handler가 없어진 group과 group이 없어진 event는 지운다. 다른 키와 사용자 handler는 건드리지 않는다.
- 설정 파일이 JSON으로 읽히지 않으면 그 파일은 바이트를 보존한 채 건너뛰고 보고한다. 다른 runtime의 해제는 계속한다.
- `.claude/hooks/worklog-gate.sh`와 `.claude/hooks/worklog-context.sh`는 어느 설정 파일도 등록하고 있지 않을 때만 지운다. 건너뛴 파일이 아직 등록하고 있을 수 있으면 스크립트를 남긴다.
- `_sdd/work_log/`의 기록은 지우지 않는다.

## 호출 범위

| 요청 | 범위 |
|---|---|
| 켜기·설치·갱신 ("work log 설정", "work log 켜줘", "훅 다시 설치"), 인자 없는 호출 | `설치·갱신`을 한다. |
| 끄기·해제 ("work log 해제", "work log 꺼줘", "remove work log") | `해제`를 한다. 해제 요청인지 분명하지 않으면 지우기 전에 한 번 묻는다. |

## 보고

- `AGENTS.md` 결과: 블록을 새로 넣었는지, 교체했는지, 이미 최신이었는지, 지웠는지. 예전 하네스의 §5를 옮기거나 지웠으면 그 사실.
- 설치·갱신이면 `references/hook-installation.md`의 `Report` 계약 전부. Codex는 사용자가 `/hooks`에서 project hook을 검토하고 신뢰해야 훅이 실행된다는 것을 남은 조치로 적는다.
- 해제면 runtime별로 지운 등록, 지우거나 남긴 스크립트, 건너뛴 설정 파일.
- `CLAUDE.md`에 `@AGENTS.md` import가 없으면 그 사실.

## Final Check

수행한 범위에 해당하는 Acceptance Criteria를 한 번 점검한다. 보완할 수 있는 누락은 고친다. 훅의 skipped·partial 상태나 trust 대기는 `references/hook-installation.md`의 종료·보고 규칙을 따른다. 외부 입력이 필요한 나머지는 원문을 보존한 채 제한된 결과로 보고하고, 완료로 적지 않는다.

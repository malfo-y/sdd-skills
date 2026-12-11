# work log를 선택 설치로 분리 (work-log-init 스킬)

<!-- spec-update-todo-input-start -->
## Spec Delta

**무엇이 왜 바뀌는가.** 지금은 `spec-create`·`spec-upgrade`가 하네스를 설치할 때 work log 규약(하네스 §5)과 훅 2개(`worklog-gate.sh` 커밋 게이트, `worklog-context.sh` 세션 시작 알림)를 항상 함께 설치한다. 사용자 결정(2026-12-11): work log 전체를 기본 설치에서 빼고, 원할 때만 새 스킬 `work-log-init`으로 설치한다.

**새로 의지하게 될 약속.**

- 기본 하네스(`SDD-HARNESS` 마커 블록)는 §0~§4다. `spec-create`·`spec-upgrade`는 훅을 설치하지 않는다.
- work log는 `AGENTS.md`의 별도 마커 블록 `SDD-WORKLOG:START`~`SDD-WORKLOG:END`(제목 `## 5. 작업 기록 (work log)`)와 훅 2개로 이뤄지고, `work-log-init`이 둘을 함께 설치·갱신·해제한다. 훅 설치 계약(`hook-installation.md`)과 스크립트의 정본은 `.claude/skills/work-log-init/references/`이고 미러는 Codex `work-log-init`과 self-host `.claude/hooks/`뿐이다.
- `spec-upgrade`의 하네스 갱신은 설치된 work log를 지우지 않는다. `SDD-WORKLOG` 블록과 훅 등록·스크립트는 건드리지 않고, 예전 하네스 블록 안에 있던 §5는 글자 그대로 `SDD-WORKLOG` 블록으로 옮긴다.
- 이 저장소는 work log를 계속 쓴다(`AGENTS.md`가 새 두 블록 형태로 바뀔 뿐 내용과 훅은 같다).

**범위 In.** 양 runtime `spec-create`·`spec-upgrade`(SKILL.md, 하네스 템플릿, 훅 reference 삭제), 신규 `work-log-init`(양 runtime), `marketplace.json`, `tools/uninstall-codex-skill-bundle.py` 목록, README, `docs/SDD_CONCEPT.md`·`SDD_WORKFLOW.md`(ko·en), self-host `AGENTS.md`·`.claude/hooks/`, `main.md`.

**범위 Out.** 훅 스크립트의 동작 변경(머리 주석의 정본 경로만 고친다). 은퇴 훅(`harness-context.sh`·`agent-watchdog.sh`) 정리는 `hook-installation.md`와 함께 `work-log-init`으로 옮겨 가며, `spec-upgrade`만 돌리는 저장소에서는 더 이상 정리되지 않는다(보고 대상).
<!-- spec-update-todo-input-end -->

## 계획

### 바꿀 자리

1. 하네스 템플릿(4 미러): §5 절 삭제, §2의 "작업을 닫기 전 … `_sdd/work_log`에 기록한다(§5)" 문장 삭제, 관리 주석 유지.
2. 신규 `.claude/skills/work-log-init/`: `SKILL.md`, `references/worklog-harness-block.md`(SDD-WORKLOG 블록 = 지금의 §5 본문), `references/hook-installation.md`·`references/hooks/*.sh`(`spec-create`에서 `git mv`, Trigger 문단과 정본 경로 주석 수정). `spec-upgrade`의 사본은 `git rm`. Codex 미러 동일.
3. `spec-create/SKILL.md`: Step 3e(훅)·관련 AC·Companion Assets·Output·Step 5 검사·Final Check 훅 문구 삭제, 3f→3e, `§0~§5`→`§0~§4`, `work-log-init` 안내 한 줄.
4. `spec-upgrade/SKILL.md`: 훅 절·확인·보고·Final Check 훅 문구 삭제, description·호출 범위의 훅 문구 정리, `§0~§5`→`§0~§4`, 설치된 work log 보존 규칙 추가.
5. self-host: `AGENTS.md`를 §0~§4 하네스 블록 + SDD-WORKLOG 블록으로, `.claude/hooks/*.sh`를 새 정본과 바이트 동일로.
6. 등록·문서: `marketplace.json` skills 배열, `tools/uninstall-codex-skill-bundle.py` 목록, README(63행 훅 설명, 스킬 표·개수), `docs/SDD_CONCEPT.md` 9·15행, `docs/SDD_WORKFLOW.md` 65행(ko·en).
7. `main.md`: 65~67행·115행·123행을 새 모델로, Spec Version 7.1.0.

### 끝나는 조건과 판정 방법

검사 스크립트 하나가 판정한다(`/usr/bin/grep`·`/usr/bin/diff`).

- **D1 기본 설치에 work log 없음**: 양 runtime `spec-create/`·`spec-upgrade/` 안에서 `hook-installation|worklog-|references/hooks|훅|hooks?\.json|settings\.json|§5|§0~§5|3f` 일치 줄이 0이다. 제외: `work-log-init`이나 `SDD-WORKLOG`를 말하는 줄(안내·보존 규칙). 두 디렉터리에 `hook-installation.md`·`hooks/`가 없다. 하네스 템플릿에 `## 5.`이 없고 `work_log` 일치 줄은 커밋 대상 목록 한 줄뿐이다.
- **D2 신규 스킬 완비**: 양 runtime `work-log-init/`에 `SKILL.md`·`references/worklog-harness-block.md`·`references/hook-installation.md`·`references/hooks/worklog-{gate,context}.sh`가 있고 claude↔codex diff hunk가 0이다. `SKILL.md`가 설치·갱신·해제와 두 reference 경로를 모두 말한다(grep).
- **D3 스크립트 바이트 동일**: 저장소 전체의 `worklog-*.sh`가 6개(2종 × `work-log-init` 2 runtime + `.claude/hooks`)이고 종류별로 바이트 동일하다. `bash -n` 통과. `worklog-context.sh` 실행 출력이 JSON으로 파싱된다. `worklog-gate.sh`에 `git commit` 입력을 주면 오늘 로그 변경이 있을 때 통과(exit 0)한다.
- **D4 하네스 일치**: 템플릿 4개 동일. 루트 `AGENTS.md`의 SDD-HARNESS 블록에 `## 5.`이 없고, SDD-WORKLOG 블록(마커 포함)이 `worklog-harness-block.md`의 블록과 바이트 동일하다.
- **D5 등록**: `marketplace.json`이 JSON으로 파싱되고 `./.claude/skills/work-log-init`을 포함한다. uninstall 목록에 `work-log-init`이 있다. `claude plugin validate .` 통과. `python3 -m unittest tools/tests/test_uninstall_codex_skill_bundle.py` 통과.
- **D6 낡은 주장 0건**: `.claude` `plugins` `docs`(`reviews` 제외) `README.md` `_sdd/spec/main.md`에서 `별도 opt-in이 아니다|not a separate opt-in|§0~§5|spec-create/references/hook|spec-upgrade/references/hook` 일치 줄 0.
- **D7 위생**: `main.md` Spec Version 7.1.0, `git diff --check HEAD` 통과, 새 파일 행 끝 공백 0.

### 계획이 기대는 외부 사실

- `hook-installation.md` 4개는 현재 동일, 스크립트 5벌도 동일(앞 작업 C5).
- Codex 번들은 `plugin.json`의 `"skills": "./skills/"`로 디렉터리를 통째로 읽으므로 별도 등록이 없다.
- 훅 스크립트 본문은 `AGENTS.md §5`를 가리킨다. 새 블록 제목이 `## 5.`을 유지하므로 그대로 맞다.
- `.claude/settings.json`·`.codex/hooks.json`(self-host 등록)은 경로가 `.claude/hooks/`라 바뀌지 않는다.

## 진행

- 현재 단계: spec 반영까지 완료(2026-12-11).
- 판정(검사 스크립트 종료 코드 0, 구현 전 기준선은 D1~D7 전부 FAIL):
  - D1 PASS: `spec-create`·`spec-upgrade`(양 runtime)에 훅·§5·3f 일치 줄 0, `hook-installation.md`·`hooks/` 없음, 템플릿에 `## 5.` 없음.
  - D2 PASS: 양 runtime `work-log-init` 파일 5개 존재, 미러 diff 0, SKILL.md가 설치·갱신·해제와 두 reference를 말한다.
  - D3 PASS: `worklog-*.sh` 6개, 종류별 바이트 동일, `bash -n` 통과, context 출력 JSON 파싱, gate는 오늘 로그 변경이 있을 때 exit 0.
  - D4 PASS: 템플릿 4개 동일, `AGENTS.md` 하네스 블록에 `## 5.` 없음, SDD-WORKLOG 블록 = reference 블록.
  - D5 PASS: marketplace JSON에 `work-log-init`, uninstall 목록 포함, `claude plugin validate .` "Validation passed", unittest 5개 통과(목록 추가 전에는 `plugin_names.issubset(LEGACY_SKILL_NAMES)`에서 실패).
  - D6 PASS: 낡은 주장 0건. D7 PASS: Spec Version 7.1.0, `git diff --check HEAD` 출력 없음.
- 계획과 달라진 결정:
  - `docs/SDD_WORKFLOW.md` §6(두 lifecycle 스킬)에는 `work-log-init`을 넣지 않았다(spec lifecycle 스킬이 아님). README와 `SDD_CONCEPT.md`가 안내한다.
  - `spec-sync.md`·`spec-create`·`spec-upgrade`의 "이력은 work log가 맡는다" 문구를 work log가 없는 저장소에서도 맞도록 고쳤다.
- 실행으로 확인하지 못한 것:
  - `work-log-init`·`spec-create`·`spec-upgrade`를 실제 호출해 보지 않았다(설치·해제·예전 하네스 §5 옮기기 모두 미실행).
  - gate가 오늘 로그 변경이 없을 때 막는 경로는 이번에 실행하지 않았다(스크립트 본문은 머리 주석만 바뀜).
  - Codex에서 `/hooks` trust와 실제 발동.
- 남은 것: 은퇴 훅(`harness-context.sh`·`agent-watchdog.sh`) 정리는 이제 `work-log-init` 설치 때만 일어난다. work log를 쓰지 않는 저장소에 그 훅이 남아 있으면 `spec-upgrade`로는 지워지지 않는다.

# 하네스 훅 2종 은퇴와 CLAUDE.md `@AGENTS.md` import 전환

<!-- spec-update-todo-input-start -->
## Spec Delta

**무엇이 왜 바뀌는가**

- `CLAUDE.md` 하네스 블록을 읽으라는 안내 한 줄에서 `@AGENTS.md` import로 바꾼다. Claude Code는 `CLAUDE.md`가 있으면 `AGENTS.md`를 스스로 읽지 않는다. 안내 한 줄은 따를지가 모델 재량이다. import는 로드할 때 내용이 들어가며 startup·compact·clear에서 모두 다시 읽힌다(2026-12-04 실측, Claude Code 2.1.336).
- `harness-context.sh`(SessionStart `clear|compact` 재주입)를 은퇴시킨다. import가 같은 일을 하고 startup도 덮는다. Codex는 `AGENTS.md`를 기본 지시로 읽으며 compact·clear 뒤에도 남는다(실측, Codex 0.173.0).
- `agent-watchdog.sh`(PostToolUse subagent nudge)를 은퇴시킨다. v5.0.0 이후 SDD 체인은 subagent를 쓰지 않는다. 남은 subagent는 pr-review 읽기 전용 리뷰 2개와 discussion 선택 위임뿐이라 효용이 적다. 반면 훅은 모든 세션의 모든 tool call마다 실행된다.

**새로 의지하게 될 약속**

- 하네스 훅 bundle은 `worklog-gate.sh`·`worklog-context.sh` 2개다.
- 하네스 내용 복원은 훅이 아니라 `CLAUDE.md`의 `@AGENTS.md` import가 맡는다.
- 하네스 설치·갱신 시 은퇴 훅 2종의 등록 group과 `.claude/hooks/` 스크립트를 지운다. 그래서 이미 설치된 repo도 spec-create/spec-upgrade 재실행으로 정리된다.

**범위**

- In: spec-create·spec-upgrade(claude·codex 4 package)의 SKILL.md·`hook-installation.md`·`references/hooks/`, self-host `CLAUDE.md`·`.claude/hooks/`·`.claude/settings.json`·`.codex/hooks.json`, `docs/SDD_CONCEPT.md`(ko·en), `_sdd/spec/`.
- Out: `worklog-*.sh` 동작 변경, decision_log 과거 entry·`docs/reviews/` 스냅샷·`_sdd` 과거 산출물 수정.
<!-- spec-update-todo-input-end -->

## 계획

**바꿀 자리**

1. `CLAUDE.md` 블록 본문: spec-create SKILL.md 3b(L172-184)·L299, spec-upgrade SKILL.md L73, self-host `CLAUDE.md`. "포인터" 표현도 import로 바꾼다.
2. 스크립트 10개 삭제: `harness-context.sh`·`agent-watchdog.sh` × (spec-create·spec-upgrade × claude·codex 4곳 + `.claude/hooks/`).
3. `hook-installation.md` 4 미러: 표·설명·복사 목록·runtime 정의 2개에서 두 훅 제거, "four" → "two", `PostToolUse` 이벤트 제거, Report notice 중 재주입 관련 줄 제거, 은퇴 훅 정리 절 추가.
4. spec-create SKILL.md Companion Assets·산출물 목록(claude·codex).
5. self-host `.claude/settings.json`·`.codex/hooks.json` 등록 제거.
6. `docs/SDD_CONCEPT.md` ko·en L15: 복원 수단을 import로 서술.
7. spec: `main.md` L66-67·L115·L123, `components.md` L43·L70, `usage-guide.md` L31-33, decision_log entry.

**끝나는 조건과 판정**

- C1 은퇴 훅 잔존 0: `/usr/bin/grep -rn -I -E "harness-context|harness_context|agent-watchdog|agent_watchdog|watchdog|PostToolUse"` 를 `_sdd/` 과거 산출물·`docs/reviews/` 를 뺀 저장소에 돌리면, 남는 것은 은퇴 정리 절의 이름 2개와 이번 spec 서술뿐이다. 스크립트 파일 0개.
- C2 import 전환: 옛 안내 문구 `단일 소스다. 작업 전`·`→ AGENTS.md 참조`·`CLAUDE.md` 포인터 표현이 `_sdd` 과거 산출물·decision_log·changelog 밖에서 0건이고, 4 SKILL.md와 self-host `CLAUDE.md` 블록 본문이 `@AGENTS.md` 한 줄이다.
- C3 개수 정합: `hook-installation.md` 안에 "four"가 0건이고 runtime 정의 JSON 2개가 `jq`로 파싱되며 등록 command가 정확히 2개씩이다.
- C4 미러 동일: 4 `hook-installation.md` md5 1종, spec-create·spec-upgrade 각 claude↔codex SKILL.md 동일, 남은 `references/hooks/*.sh` 각 5사본(4 reference + self-host) md5 1종.
- C5 self-host 설정: `.claude/settings.json`·`.codex/hooks.json`이 파싱되고, 각 runtime 정의의 SDD group과 같다.
- C6 은퇴 정리 규칙: `hook-installation.md`에 은퇴 훅 2종의 group 제거·스크립트 삭제·보고 규칙이 있다(인용으로 판정).
- C7 `git diff --check` 무출력.

**외부 사실**

- 마커 주석 안의 `@AGENTS.md` import도 로드된다(2026-12-04 `claude -p` 실측, sentinel 응답).
- 4 package의 SKILL.md·`hook-installation.md`는 지금 claude↔codex 바이트 동일이다(cmp).

## 진행

- 현재 단계: 완료(spec 반영까지).
- 판정: C1~C7 PASS. 검사 스크립트로 변경 전 C1·C2·C3·C4·C6 FAIL을 확인했고, 변경 후 전부 PASS다. C5·C7은 회귀 감시용이다.
- 계획과 달라진 결정: Existing file 절의 group 교체 대상을 "현행 2개 스크립트"로 좁혔다. 은퇴 스크립트가 canonical group 없는 교체 대상으로 읽히는 것을 막기 위해서다. 은퇴 정리는 malformed 설정이 은퇴 훅을 여전히 등록할 수 있으면 스크립트를 남기게 했다. 남은 등록이 없는 파일을 가리키지 않게 하기 위해서다.
- 실행으로 확인하지 못한 것: consumer repo에서 `spec-upgrade`로 은퇴 정리를 돌린 확인, mixed group·malformed 설정의 정리, 플러그인 갱신 뒤 설치본 스킬 호출, Codex `/hooks` 재신뢰.
- 계획 리뷰 반영: "포인터" 표현이 spec-create SKILL.md L153·156·180·297, spec-upgrade SKILL.md L102에도 있어 C2에 넣었다. `tools/tests`에는 훅 관련 검사가 없다. spec 버전은 main 본문이 바뀌므로 6.1.0 → 6.2.0, changelog entry 추가.

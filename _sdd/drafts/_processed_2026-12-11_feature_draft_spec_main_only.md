# spec 저장 단위를 main.md 단일 파일로 축소

<!-- spec-update-todo-input-start -->
## Spec Delta

**무엇이 왜 바뀌는가.** global spec의 저장 단위를 `_sdd/spec/main.md` 하나로 줄인다. 지금까지 스킬은 보조 spec 파일(`components.md`·`code-map.md`·`usage-guide.md`·`<domain>.md`), 기록 파일(`decision_log.md`·`logs/changelog.md`), 보고서 파일(`logs/spec_review_report.md`·`logs/spec-rewrite-plan.md`)을 만들고 갱신했다. 사용자 판단(2026-12-11): 보조 문서는 실제로 읽히지 않고 갱신 비용만 든다.

**새로 의지하게 될 약속.**

- `spec-create`·`spec-upgrade`·`sdd-orchestrator`(spec 반영)가 `_sdd/spec/` 안에 쓰는 spec 파일은 `main.md`뿐이다. 일회성 입력 파일(`user_spec.md`·`user_draft.md`)은 저장 대상이 아니라 입력이므로 그대로다.
- 결정의 이력·근거 서사·실측 수치는 spec에 두지 않는다. 커밋·PR과 하네스의 work log가 맡는다. `main.md` §3에는 현재 유효한 결정과 한 줄 이유만 둔다.
- `Strategic Code Map`은 `main.md` 안의 짧은 appendix로만 둔다. 별도 파일로 빼지 않는다.
- `spec-upgrade`는 `main.md` 밖의 예전 spec 파일을 이전 모델의 잔재로 본다. 판단을 바꾸는 내용만 `main.md`로 옮기고, 남은 파일의 삭제는 사용자 승인을 받는다.
- 하네스 work log 항목의 `포인터`에서 decision log 링크를 뺀다.

**범위 In.** 양 runtime의 `spec-create`·`spec-upgrade`·`sdd-orchestrator/references/spec-sync.md`, 하네스 템플릿과 work log 게이트 문구(4 미러 + self-host), `docs/SDD_SPEC_DEFINITION.md`·`docs/SDD_WORKFLOW.md`(ko·en), 이 저장소의 `_sdd/spec/`(보조 파일 삭제, `main.md` 정리).

**범위 Out.** `_sdd/spec/` 밖의 문서(README, `docs/`, `_sdd/guides/`)는 spec이 아니므로 그대로다. `docs/reviews/`·`_sdd/work_log/`·`_sdd/drafts/`·`.sdd-workbench/`의 과거 기록은 고치지 않는다. `ralph-loop-init`의 `ralph/decisions.md`(Ralph Decision Log)와 `pr-review` 체크리스트의 프로젝트 CHANGELOG는 다른 대상이다. gitignore된 로컬 `_sdd/spec/prev/`(74개, git 복구 불가)는 이 작업에서 지우지 않는다.
<!-- spec-update-todo-input-end -->

## 계획

### 바꿀 자리

Claude 쪽을 고친 뒤 Codex 미러에 같은 변경을 옮긴다. 미러는 `template-full.md`·`template-compact.md`(각 1 hunk, `/guide-create` ↔ `$guide-create`)를 빼고 동일하다.

1. `sdd-orchestrator/references/spec-sync.md`: 입력 5번(decision_log)·legacy `DECISION_LOG.md` 삭제, "어디에 쓰는가"를 `main.md` 한 곳으로, 보조 파일·분할 구조 규칙 삭제, "기록" 단계 삭제(이력은 spec 밖), 끝내기 전 확인의 changelog·기록 항목 삭제.
2. `spec-create/SKILL.md`: 구조 선택(multi-file)·보조 파일·decision_log 관련 AC·Lens·Hard Rule·Structure Decision·Step 1/2/4/5·Output Contract 정리. `examples/additional-specs.md` 삭제(보조 파일·분할 안내가 본문)와 Companion Assets 항목 삭제.
3. `spec-create/references/template-full.md`(분리 안내 주석), `examples/complex-project-spec.md`(분리 문장·supporting surface 문구).
4. `spec-upgrade/SKILL.md`: description의 split 문구, code map 보조 문서 분리, 점검 범위, 보고서 파일 경로, decision_log 기록, rewrite-plan 파일, 분할 축 삭제. 예전 spec 파일 처리 규칙 추가. `references/spec-format.md`, `examples/after-upgrade.md` 정리.
5. 하네스: `agents-harness-template.md` ×4, `worklog-gate.sh` ×4 + `.claude/hooks/worklog-gate.sh`, 루트 `AGENTS.md`의 "decision log" 포인터 문구.
6. docs: `SDD_SPEC_DEFINITION.md` §4 Strategic Code Map 배치·§7 표·§9·§10, `SDD_WORKFLOW.md` 64~65행 (ko·en).
7. 이 저장소 spec: 복구 tag `spec-supporting-surfaces-final`(현 HEAD 69cc6af) → `git rm`으로 `components.md`·`usage-guide.md`·`decision_log.md`·`logs/` 삭제 → `main.md` 헤더 포인터·In Scope·decision_log 포인터 3곳·Supporting Surfaces 절 정리, 결정 행 추가, Spec Version 7.0.0.

### 끝나는 조건과 판정 방법

검사 스크립트 하나(`check.sh`)가 아래를 판정한다. 모두 `/usr/bin/grep`·`/usr/bin/diff`를 쓴다. 대상 경로는 `.claude/` `plugins/` `docs/`(`docs/reviews/` 제외) `tools/` `.codex/` `README.md` `AGENTS.md` `_sdd/spec/main.md`.

- **C1 잔존 0건**: 아래 패턴의 일치 줄이 0이다.
  - (a) `decision[_ -]log` (대소문자 무시). 제외: `ralph-loop-init/`.
  - (b) `components\.md` `code-map\.md` `usage-guide` `changelog\.md` `spec/logs` `spec-rewrite-plan` `spec_review_report` `additional-specs`.
  - (c) `supporting (file|surface)` `multi-file` `single-file` `split` `보조 spec` — `spec-create/`·`spec-upgrade/`·`sdd-orchestrator/`·docs·`main.md` 안. `분할`은 `spec-create/SKILL.md`·`spec-upgrade/SKILL.md`·`spec-format.md`·docs 두 파일 안에서 0.
  - (d) `보조 문서`. 제외: `guide-create/SKILL.md`(guide를 가리킴), `README.md`(SDD_CONCEPT 레이어 이름).
- **C2 미러 동일**: 고친 파일마다 claude↔codex `/usr/bin/diff` hunk 수가 작업 전과 같다(템플릿 2개 = 1, 나머지 = 0). `additional-specs.md`는 양쪽 모두 없다.
- **C3 저장소 spec**: `git ls-files _sdd/spec`의 출력이 `_sdd/spec/main.md` 한 줄이고, tag `spec-supporting-surfaces-final`의 트리에 `decision_log.md`가 있다.
- **C4 main.md**: 상대 링크가 모두 존재하는 파일을 가리키고, 헤더가 `Spec Version: 7.0.0`·`Last Updated: 2026-12-11`이다.
- **C5 하네스 미러**: `agents-harness-template.md` 4개가 서로 동일하고 `worklog-gate.sh` 5개가 서로 동일하다. 루트 `AGENTS.md`의 work log 항목 줄이 템플릿의 같은 줄과 글자 단위로 같다.
- **C6 위생**: `git diff --check` 통과, `claude plugin validate .` 통과.

### 계획이 기대는 외부 사실

- plugin 버전은 `main.md` 헤더에만 있다(`6.2.0` 전수 검색 결과 다른 파일 없음).
- `_sdd/spec/prev/`는 `.gitignore:7`로 추적되지 않는다. `git ls-files _sdd/spec` = 루트 4 + `logs/` 15.
- `additional-specs.md`를 가리키는 곳은 양 runtime `spec-create/SKILL.md:66`뿐이다.
- `tools/`의 테스트는 위 식별자를 참조하지 않는다.

## 진행

- 현재 단계: spec 반영까지 완료(2026-12-11). 커밋은 하지 않았다(요청 없음).
- 판정(검사 스크립트 종료 코드 0, 구현 전 기준선은 C1~C4 FAIL):
  - C1 PASS: (a)~(d) 일치 줄 0.
  - C2 PASS: 템플릿 2개 hunk 1, 나머지 0, `additional-specs.md` 양쪽 없음.
  - C3 PASS: `git ls-files _sdd/spec` = `_sdd/spec/main.md`. tag `spec-supporting-surfaces-final` → 69cc6af(로컬 tag, push 안 함).
  - C4 PASS: `main.md` 상대 링크 전부 유효, Spec Version 7.0.0, Last Updated 2026-12-11.
  - C5 PASS: 하네스 템플릿 4개 동일, `worklog-gate.sh` 5개 동일, `AGENTS.md` 항목 줄 일치.
  - C6 PASS: `git diff --check HEAD` 출력 없음, `claude plugin validate .` "Validation passed".
- 계획과 달라진 결정:
  - C1의 전제 수정: 새 규칙이 예전 파일을 이름으로 가리켜야 하므로(`spec-upgrade`의 "예전 spec 파일", `spec-sync.md`의 "예전 파일", `spec-create`의 "만들지 않는다", `main.md`의 "spec 저장 단위" 행) 그 줄은 C1에서 제외했다.
  - C1c가 계획에 없던 자리를 잡았다: `docs/SDD_SPEC_DEFINITION.md` §8의 스킬별 추가 축(`single-file default`, `body/log placement`), `main.md:125`의 decision_log 포인터. 모두 고쳤다.
  - `spec-upgrade`의 점검 보고서 파일과 rewrite-plan 파일은 경로를 옮기지 않고 없앴다(채팅 보고로 대체).
- 구현 리뷰에서 고친 것: `spec-create` AC의 "구조를 선택했다" 문구(구조 선택이 없어짐).
- 실행으로 확인하지 못한 것:
  - 고친 스킬을 실제 호출해 본 적은 없다. 설치된 플러그인은 커밋·push·갱신 전까지 예전 본문이다.
  - 예전 spec 파일이 있는 다른 저장소에서 `spec-upgrade`가 새 규칙대로 옮기고 삭제 승인을 묻는지.
- 남은 것: 없음. 로컬 `_sdd/spec/prev/`(74개, gitignore·git 복구 불가)는 사용자 승인 뒤 지웠고 `.gitignore`의 해당 줄도 같은 커밋에서 뺐다.

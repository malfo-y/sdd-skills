<!-- 이 파일은 work log 규약 블록의 정본이다.
     정본 = .claude/skills/work-log-init/references/; Codex `work-log-init`의 같은 파일은 미러다. 수정 시 2곳을 동기화한다.
     아래 SDD-WORKLOG 마커 블록이 소비 repo의 AGENTS.md로 들어가는 본문이다. `<…>`는 나중에 work log 항목을 쓸 때 채우는 자리이므로 치환하지 않는다. 이 관리 주석 자체는 AGENTS.md로 복사하지 않는다. -->
<!-- SDD-WORKLOG:START -->
## 5. 작업 기록 (work log)

- 각 작업 단위 종료 시 예외 없이 `_sdd/work_log/<yyyy-mm-dd>.md`에 항목을 append 한다(그날 파일이 없으면 생성). 작업 단위 = SDD 단계(논의·계획·구현·리뷰) 종료, 또는 그 밖의 독립 커밋. *작성*은 항상, 과거 로그 *읽기*만 on-demand(포렌식, §1 읽기 대상 아님).
- 항목: `## <순번/HH:MM> <제목> (<실행 모델명>)` 아래 `무엇/왜` · `결과` · `포인터`(관련 커밋·문서 링크) · `요약`(따로 남은 게 없을 때만 인라인).
- 모델명은 모든 항목 제목에 병기하고, 리뷰를 다른 모델로 돌렸으면 그 수치 옆에도 적는다(예: `pr-review (opus-5): H2 M2`) — 모델별 finding 밀도 비교용.
- 포인터로 충분하면 `요약` 생략(중복 금지). 수동 작업도 포함.
- 이 규약은 커밋 게이트(`.claude/hooks/worklog-gate.sh`, PreToolUse 훅)로 강제된다 — 오늘 로그에 미커밋 변경이 없으면 **세션의 첫 `git commit`이 거부**된다(이후 분할 커밋은 통과). 로그가 불필요한 커밋은 `SDD_SKIP_WORKLOG=1 git commit ...` 로 우회한다.
<!-- SDD-WORKLOG:END -->

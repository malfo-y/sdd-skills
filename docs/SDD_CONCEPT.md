# SDD Concept

이 문서는 SDD가 정보를 어떤 레이어에 배치하는지 설명한다.

## 1. 핵심 레이어

| Layer | 역할 | 담는 것 |
|------|------|---------|
| Harness (AGENTS.md, 선택 시 work log 훅) | repo 작업 규약(how) / 작업 진입 | 작업 원칙, 읽는 순서, 검증 표준, 워크플로우 단계 순서, 판단 기준 포인터. `work-log-init`으로 work log를 켜면 작업 기록 규약과 그것을 강제하는 훅이 더해진다 |
| Global spec | repo-wide 판단 기준 | 개념, 경계, 핵심 결정 |
| Temporary spec | 변경 실행 청사진 | delta, scope, task별 contract/AC, target files |
| Code/Test | 실제 동작과 세부 truth | 구현, 실행 흐름, 세부 contract |
| Guide/README/Refs | 보조 설명 | 사용 예시, 환경 상세, 참조 정보 |

하네스는 별도 레이어이며 global spec 본문을 키우지 않는다. 이해(what/why)는 global spec, 작업 규약(how)은 하네스가 담는다. 기본 하네스는 문서 규약이다. work log는 선택 사항이며, 켜면 규약과 함께 그것을 **강제**하는 실행 자산(work log 커밋 게이트)이 설치된다. 하네스 내용 자체는 `CLAUDE.md`의 `@AGENTS.md` import로 들어간다. 읽으라는 안내와 달리 import는 모델 재량 없이 startup·compact·clear 때마다 내용을 넣는다(Codex는 `AGENTS.md`를 기본 지시로 읽는다). 산문으로만 적힌 규약은 지켜지지 않고 컨텍스트에서 사라진 규약은 존재하지 않는 것과 같다는 관찰이, 이 레이어에 import를 두고 work log에 실행 자산을 묶은 이유다. 하네스는 스킬 카탈로그·라우팅 표를 담지 않고(설치된 SDD 스킬을 가리킨다), repo-specific 행동 트리거도 담지 않는다(이는 global spec Guardrails가 단일 소스다).

## 2. Global Spec의 역할

global spec은 repo를 어떤 문제와 관점으로 읽어야 하는지, 어디까지가 scope인지, 어떤 guardrail과 핵심 결정이 유지되어야 하는지를 고정한다.

global spec이 담당하는 것:

- 배경 및 high-level concept
- scope / non-goals / guardrails
- 핵심 설계와 주요 결정

global spec이 기본적으로 담당하지 않는 것:

- feature-level usage guide
- feature-level contract / validation detail
- exhaustive inventory
- 코드에서 바로 복구 가능한 설명

## 3. Temporary Spec의 역할

temporary spec은 변경 하나를 실행하기 위한 문서다.

temporary spec이 담당하는 것:

- 이번 변경이 무엇을 바꾸는가
- 어떤 경계가 달라지는가
- 어떤 contract / invariant delta가 있는가
- 어디를 건드리는가
- 무엇으로 검증할 것인가

즉 global spec이 repo-wide 판단 기준이라면, temporary spec은 작업 단위 청사진이다.

## 4. Guide의 역할

guide는 별도 영구 spec 계층이 아니라, 필요할 때 만드는 companion surface다.

적합한 경우:

- 특정 feature의 사용 흐름을 빠르게 설명해야 할 때
- 리뷰어에게 bounded context가 필요할 때
- 코드만 읽는 것보다 guide가 더 빠른 경우

guide는 global spec을 대체하지 않고, temporary spec을 영구 저장소로 바꾸지도 않는다.

## 5. 정보 배치 원칙

정보를 어디에 둘지 판단할 때는 아래 순서를 따른다.

1. repo-wide 판단 기준인가
2. 특정 feature의 실행 문맥인가
3. supporting reference인가
4. 코드를 보면 바로 복구되는가

판단 기준:

- 1에 가깝다면 global spec 후보다.
- 2에 가깝다면 temporary spec 또는 guide 후보다.
- 3에 가깝다면 README나 별도 docs 후보다.
- 4에 가깝다면 문서보다 code/test/review가 더 적절하다.

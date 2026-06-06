# Agent-Driven Project Template

사람과 AI 에이전트가 같은 기준으로 프로젝트를 진행하기 위한 기본 템플릿입니다.

이 템플릿은 구현 자체보다 작업 방식의 기준을 먼저 제공합니다. 에이전트가 코드를 수정하기 전에 목표를 확인하고, 필요한 문맥만 읽고, 실행 계획을 남기며, 구현 후에는 계획과 실제 변경이 어긋나지 않았는지 검토하도록 설계되어 있습니다.

## What This Provides

- `AGENTS.md`: 에이전트가 작업할 때 따르는 기본 행동 규칙
- `ARCHITECTURE.md`: 프로젝트 구조와 모듈 책임을 기록하는 문서
- `DESIGN.md`: UI 작업 시 지켜야 할 디자인 기준
- `docs/exec-plans/`: 기능 단위 실행 계획을 작성하고 추적하는 공간
- `docs/conventions/`: 브랜치, 커밋, PR 작성 규칙
- `.claude/`: Claude용 명령과 에이전트 역할 정의
- `.codex/`: Codex용 에이전트 역할 정의
- `.github/`: 이슈, PR, CI 템플릿

## How To Use

1. 이 템플릿을 새 프로젝트의 시작점으로 복사합니다.
2. `AGENTS.md`를 열어 프로젝트에 맞지 않는 규칙을 조정합니다.
3. `ARCHITECTURE.md`에 현재 프로젝트의 시스템 경계, 폴더 구조, 모듈 책임을 채웁니다.
4. UI가 있는 프로젝트라면 `DESIGN.md`에 실제 디자인 토큰과 레이아웃 규칙을 기록합니다.
5. 브랜치, 커밋, PR 규칙이 팀 방식과 맞는지 `docs/conventions/`를 확인합니다.
6. 새 기능을 시작할 때는 `docs/exec-plans/templates/feature-plan.md`를 복사해 `docs/exec-plans/active/`에 실행 계획을 만듭니다.
7. 구현이 끝나면 계획의 체크리스트와 검증 결과를 갱신하고, 완료된 계획은 `docs/exec-plans/completed/`로 이동합니다.

## Workflow

기본 작업 흐름은 다음과 같습니다.

```text
plan -> issue -> branch -> implement -> review -> complete -> pull request
```

작은 수정은 실행 계획 없이 진행할 수 있습니다. 기능 축이 생기거나, 여러 파일에 걸친 변경이 있거나, 요구사항과 구현 사이의 계약을 추적해야 한다면 실행 계획을 작성합니다.

## Working With Agents

에이전트에게 작업을 맡길 때는 먼저 목표와 성공 기준을 분명히 전달합니다.

좋은 요청 예시:

```text
예약 생성 기능의 실행 계획을 작성해줘.
API 계약과 UI 연동 범위를 분리해서 docs/exec-plans/active/에 남겨줘.
```

```text
active plan의 API 구현 범위만 진행해줘.
contract와 다르면 구현하지 말고 멈춰서 알려줘.
```

```text
이번 변경이 plan과 어긋나는지 리뷰해줘.
drift, 누락된 검증, 불필요한 변경 위주로 봐줘.
```

## Documentation Policy

모든 문서를 처음부터 만들 필요는 없습니다.

필요한 문서가 이미 있으면 에이전트가 해당 문서를 읽고 작업합니다. 필요한 문서가 없으면 현재 요청과 코드 맥락을 기준으로 작업하되, 불명확한 결정은 실행 계획의 `Open decisions`에 남기거나 사용자에게 확인합니다.

새 문서는 반복되는 규칙, 중요한 결정, 여러 작업자가 공유해야 하는 계약이 생겼을 때 추가합니다.

## Customization Checklist

새 프로젝트에 적용한 뒤 아래 항목을 확인합니다.

- [ ] `AGENTS.md`의 작업 흐름이 팀 방식과 맞는가?
- [ ] `ARCHITECTURE.md`에 실제 프로젝트 구조가 반영되었는가?
- [ ] `DESIGN.md`가 현재 UI 스택과 디자인 시스템에 맞는가?
- [ ] 브랜치 기본 대상이 `dev`인지 `main`인지 확인했는가?
- [ ] 이슈와 PR 템플릿의 라벨, 제목 형식이 저장소 설정과 맞는가?
- [ ] CI와 Husky hook을 실제로 사용할지 결정했는가?
- [ ] 환경변수는 `.env.example`로만 공유하고 실제 `.env`는 커밋하지 않는가?

# Claude Code Agents

개인/팀 프로젝트에서 공통으로 쓰는 Claude Code subagent 모음입니다. 각 에이전트는 좁은 역할과 명확한 경계를 갖도록 설계되어, 메인 세션에서 적절히 위임할 때 토큰 낭비 없이 집중된 결과를 반환합니다.

## 📦 Installation

Claude Code는 다음 두 위치에서 subagent를 자동으로 로드합니다:

| Scope | Path | 용도 |
|-------|------|------|
| User (global) | `~/.claude/agents/` | 모든 프로젝트에서 공통으로 사용 |
| Project | `<repo>/.claude/agents/` | 해당 프로젝트에서만 사용 |

### Global 설치

```bash
git clone <this-repo> ~/claude-agents
mkdir -p ~/.claude/agents
cp ~/claude-agents/*.md ~/.claude/agents/
```

### Project 설치 (특정 레포에서만)

```bash
mkdir -p .claude/agents
cp /path/to/this-repo/*.md .claude/agents/
```

설치 후 Claude Code 세션을 재시작하면 `description` 조건에 매칭될 때 자동으로 호출되거나, `Agent` 도구로 직접 지정 호출할 수 있습니다.

## 🗂 Agent catalog

| Agent | 역할 | 도구 | 모델 | 파일 수정 |
|-------|------|------|------|----------|
| [`explore`](./explore.md) | 코드 탐색, 심볼 검색, 구조 파악 | Read, Grep, Glob | haiku | ❌ |
| [`review`](./review.md) | 정확성/보안/버그/컨벤션 리뷰 | Read, Grep, Glob, Bash | sonnet | ❌ |
| [`performance`](./performance.md) | 런타임 리소스 병목 정적 분석 | Read, Grep, Glob | sonnet | ❌ |
| [`test`](./test.md) | 테스트 실행·분석·커버리지 | Read, Grep, Glob, Bash | sonnet | ❌ |
| [`dependency`](./dependency.md) | 의존성 버전/취약점/미사용 감사 | Read, Grep, Glob, Bash | sonnet | ❌ |
| [`docs`](./docs.md) | 문서/JSDoc/docstring 생성·갱신 | Read, Grep, Glob, Edit, Write | sonnet | ✅ |

## 🧭 Agent boundaries

에이전트 간 역할이 겹치지 않도록 경계를 명확히 해뒀습니다. 헷갈릴 때 참고하세요:

| 상황 | 담당 에이전트 | 이유 |
|------|---------------|------|
| "이 코드 느려요" | `performance` | 런타임 리소스 관점 |
| "이 코드 버그 있어요" | `review` | 정확성/로직 관점 |
| "테스트 왜 실패하죠?" | `test` | 실행 및 원인 분석 |
| "취약점 있는 패키지 있나요?" | `dependency` | CVE/audit 관점 |
| "이 함수 뭐하는 거죠?" | `explore` | 읽기·탐색 후 설명 |
| "이 함수 문서화해주세요" | `docs` | 파일 수정 (JSDoc/docstring) |

### 하지 않는 것들

- `performance`는 **측정하지 않습니다** — 정적 분석만. 벤치마크·프로파일링은 메인 세션에서.
- `review`는 **코드를 고치지 않습니다** — 제안만. 적용은 caller가.
- `test`는 **실패 테스트를 수정하지 않습니다** — 원인 진단과 누락 테스트 제안만.
- `dependency`는 **패키지를 설치·제거·업그레이드하지 않습니다** — audit은 read-only.
- `explore`는 **파일을 편집하거나 실행하지 않습니다** — 탐색 전용.

## 🤖 Model selection rationale

| Model | 사용 에이전트 | 이유 |
|-------|--------------|------|
| `haiku` | `explore` | Glob/Grep/Read 위주의 경량 탐색. 속도·비용 우선. |
| `sonnet` | 나머지 5개 | 원인 분석, 다단 추론, 보안 판단 필요. |

복잡한 아키텍처 추론이 필요하면 `explore` 대신 메인 세션(Opus/Sonnet)에서 직접 수행하거나, 별도 에이전트를 쓰세요.

## 🌐 Language policy

- **Frontmatter `description`**: 한국어 — 메인 세션이 한국어로 작동할 때 트리거 매칭이 자연스럽도록
- **Prompt body**: 영어 — 모델의 지시 따르기 성능이 영어에서 가장 안정적
- **에이전트가 유저에게 내는 응답**: 요청 언어를 따름 (메인 세션이 한국어면 한국어로)

## 🧪 Usage examples

### 자동 호출 (description trigger)

```
User: 이 PR 머지 전에 한번 봐줘
  → review 에이전트가 자동으로 트리거됨 (git diff 기준 리뷰)

User: 프론트엔드가 느린 것 같아
  → performance 에이전트가 자동 트리거
```

### 명시적 호출

```
User: explore 에이전트로 auth 관련 파일 다 찾아줘
User: test 에이전트로 단위 테스트만 돌리고 결과 요약해줘
```

## 🛠 Customizing

각 파일의 프론트매터에서 다음을 자유롭게 바꾸세요:

- `model`: 비용/품질 트레이드오프에 맞게 (`haiku` / `sonnet` / `opus`)
- `tools`: 필요한 도구만 남기거나 추가 (도구가 많을수록 비용/지연 증가)
- `description`: 프로젝트 맥락에 맞는 트리거 조건 추가

본문(프롬프트)도 팀 컨벤션에 맞게 수정하세요 — 예컨대 회사 내부 보안 체크리스트, 특정 프레임워크 관례 등.

## 📄 License

MIT (또는 프로젝트에 맞게 변경)

## 🤝 Contributing

1. 새 에이전트는 단일 책임 원칙을 지킬 것 (하나의 명확한 역할)
2. `description`에는 반드시 **anti-trigger**(언제 쓰지 말지)를 포함
3. 읽기 전용 에이전트와 쓰기 가능 에이전트를 뚜렷이 구분
4. 다른 에이전트와 경계가 겹치면 README의 boundary 표를 업데이트

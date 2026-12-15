# agent-plugins

공개된 에이전트 플러그인을 여러 코딩 에이전트 환경에서 바로 설치할 수 있도록 멀티 매니페스트 마켓플레이스 형태로 제공하는 비공식 개인 패키징 저장소입니다. Cursor 및 각 업스트림 플러그인 제작자와 공식적으로 제휴하거나 승인받은 저장소가 아니며, 각 플러그인의 저작권과 라이선스는 원저작자에게 있습니다.

## 지원 환경

| 에이전트 | 마켓플레이스 / 매니페스트 |
| --- | --- |
| **Cursor** | `.cursor-plugin/marketplace.json`, `plugins/<name>/.cursor-plugin/plugin.json` |
| **Claude Code** | `.claude-plugin/marketplace.json`, `plugins/<name>/.claude-plugin/plugin.json` |
| **Codex** | `.agents/plugins/marketplace.json`, `plugins/<name>/.codex-plugin/plugin.json` |
| **Antigravity** | `plugins/<name>/plugin.json` (Agent Plugins 1.0.0) |
| **Grok Build** | `.grok-plugin/marketplace.json`, `plugins/<name>/.grok-plugin/plugin.json` |

## 포함된 플러그인

| 플러그인 | 버전 | 설명 | 업스트림 | 라이선스 |
| --- | --- | --- | --- | --- |
| `cursor-team-kit` | `1.2.0` | CI, 코드 리뷰, 배포, 로컬 자동화, 검증 및 `/deslop` 스킬 모음 (스킬 18개, 에이전트 2개, 룰 2개) | [cursor/plugins](https://github.com/cursor/plugins/tree/main/cursor-team-kit) (`f99500f`) | MIT |
| `pstack` | `0.15.51` | `/poteto-mode` 기반 엔지니어링 워크플로, 원칙, 검증 스킬 모음 (스킬 60개, 에이전트 2개) | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) (`f99500f`) | MIT |

## 설치 방법

### Cursor

팀/커스텀 마켓플레이스로 `https://github.com/Potato-Y/agent-plugins` 를 추가하거나, Cursor에서 플러그인을 설치합니다.

```text
/add-plugin cursor-team-kit
/add-plugin pstack
```

### Claude Code

```text
/plugin marketplace add Potato-Y/agent-plugins
/plugin install cursor-team-kit@agent-plugins
/plugin install pstack@agent-plugins
```

> `pstack`은 Claude Code용 어댑터 문서를 포함하고 있습니다: `plugins/pstack/docs/harness/claude-code.md`

### Codex

```bash
npx codex-marketplace add Potato-Y/agent-plugins --plugins
```

또는 개별 플러그인 설치:

```bash
npx codex-marketplace add Potato-Y/agent-plugins/plugins/cursor-team-kit --plugin
npx codex-marketplace add Potato-Y/agent-plugins/plugins/pstack --plugin
```

### Antigravity

GitHub 하위 경로에서 직접 설치하거나 로컬 클론 후 설치합니다.

```bash
agy plugin install https://github.com/Potato-Y/agent-plugins/tree/main/plugins/cursor-team-kit
agy plugin install https://github.com/Potato-Y/agent-plugins/tree/main/plugins/pstack
```

### Grok Build

```bash
grok plugin marketplace add Potato-Y/agent-plugins
grok plugin install cursor-team-kit --trust
grok plugin install pstack --trust
```

## 크로스 에이전트 호환성 참고

- 원본 파일은 `cursor/plugins` (`f99500f`)에서 벤더링했으며 각 플러그인의 `LICENSE`(MIT)와 저작권 표기를 유지했습니다.
- 비-Cursor 로더에서 에러가 발생하는 Cursor 전용 `model:` 지정(`cursor-team-kit/agents/ci-watcher.md`의 `fast`, `pstack/agents/poteto-agent.md`의 `claude-opus-5-5-xhigh-fast`)을 제거해 각 호스트 환경의 기본 모델을 따르도록 했습니다.
- `cursor-team-kit/rules/*.mdc`는 Cursor 전용 룰 파일이며 다른 에이전트에서는 무시됩니다.
- `pstack`의 `automations/` 및 Cursor 전용 기능(Bugbot, Cursor Automations 등)은 해당 기능이 있는 환경에서만 동작합니다.

# .agents

Каталог, где Codex ищет скиллы, а Claude Code видит их через ссылку `.claude/skills`. Каталог `.agents/skills` не коммитится. Его собирает mise из секции `[skills]` в `mise.toml`, по ссылке на каждый скилл, и записывает ссылки в `.git/info/exclude`. Ссылки появляются после `mise install` или первого `mise run`.

Свои скиллы лежат в [skills/](../skills/), чужие mise скачивает. Подробности в [docs/agents/agent-settings.md](../docs/agents/agent-settings.md).

| Скилл | Откуда | Когда нужен |
| --- | --- | --- |
| `add-ast-grep-rule` | `skills/` | Общее соглашение для шаблонов нужно проверять кодом |
| `hk-configure` | `github:jdx/hk` | Правка шагов и хуков в `hk.pkl` |
| `hk-debug` | `github:jdx/hk` | Шаг hk упал или пропущен |

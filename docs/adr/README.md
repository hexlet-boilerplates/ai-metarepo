# docs/adr

Решения, которые действуют на все репозитории метарепозитория. Решение одного клона записывается в самом клоне.

## Журнал

| Номер | Решение | Статус |
| --- | --- | --- |
| [0001](0001-clones-via-ghorg-not-submodules.md) | Клоны через ghorg, без submodules | superseded by 0004 |
| [0002](0002-only-agents-md.md) | Только `AGENTS.md`, без `CLAUDE.md` | accepted |
| [0003](0003-rules-as-code.md) | Общие правила проверяются кодом | accepted |
| [0004](0004-clones-via-mise-bootstrap-repos.md) | Клоны через `[bootstrap.repos]` в mise, без submodules | accepted |
| [0005](0005-worktree-set-per-task.md) | Набор worktrees на задачу, без CLI `meta` | accepted |
| [0006](0006-secrets-via-fnox.md) | Секреты через fnox, по списку на задачу | accepted |

## Отклонённые варианты

Указатель для быстрой проверки идеи до того, как её предлагать. Причины записаны в самих ADR, здесь их не повторяют.

| Вариант | Где отклонён |
| --- | --- |
| Git submodules для клонов | [0001](0001-clones-via-ghorg-not-submodules.md), [0004](0004-clones-via-mise-bootstrap-repos.md) |
| Манифест с хешами коммитов, как у `repo` и `west` | [0001](0001-clones-via-ghorg-not-submodules.md) |
| Родительский каталог без git | [0001](0001-clones-via-ghorg-not-submodules.md) |
| ghorg для клонирования | [0004](0004-clones-via-mise-bootstrap-repos.md) |
| Клоны рядом с метарепозиторием через `--add-dir` | [0002](0002-only-agents-md.md) |
| `CLAUDE.md` с импортом `@AGENTS.md` или ссылкой на него | [0002](0002-only-agents-md.md) |
| Общее правило словами в `AGENTS.md` | [0003](0003-rules-as-code.md) |
| Хук pre-commit метарепозитория для проверки клонов | [0003](0003-rules-as-code.md) |
| CLI `meta` (gitkb/meta) и его `.meta.yaml` | [0005](0005-worktree-set-per-task.md) |
| MCP-сервер для работы с клонами | [0005](0005-worktree-set-per-task.md) |
| Любая правка только в worktree | [0005](0005-worktree-set-per-task.md) |
| Секреты в `.env` или в `[env]` | [0006](0006-secrets-via-fnox.md) |

Новый отклонённый вариант попадает сюда вместе с ADR, где он разобран.

## Формат

Файл называется `<номер>-<слаг>.md`, номер четырёхзначный и не переиспользуется. В шапке `status: accepted`, при пересмотре старое решение получает `superseded` и ссылку на новое, а не удаляется. Заголовок формулирует само решение. Дальше идут абзац с решением и причиной, раздел «Considered Options» с отвергнутыми вариантами и раздел «Consequences» с ценой.

Запись нужна, чтобы агент не пересматривал принятое решение заново. Вариант, который уже рассматривали и отвергли, записан вместе с причиной, и агент не предложит его снова.

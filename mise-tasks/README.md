# mise-tasks

Каждая задача лежит отдельным исполняемым файлом. Имя файла это имя задачи, `mise run clone` запускает `mise-tasks/clone`.

## Как добавить задачу

Создайте файл с shebang `#!/usr/bin/env bash`, строкой `#MISE description="..."` и правами на исполнение (`chmod +x`). Аргументы объявляются строками `#USAGE arg "<имя>"`, значение приходит в переменной `usage_<имя>`. Задача выполняется с рабочим каталогом в корне метарепозитория, даже если `mise run` вызван из клона. Каталог вызова хранит `MISE_ORIGINAL_CWD`. Задача клона с тем же именем перекрывает задачу метарепозитория.

Задача, которая меняет клоны, добавляет строку `#MISE lock="repos-{{ config_root | hash(len=8) }}"`, как `clone` и `pull`. Тогда параллельные запуски таких задач идут по очереди.

Задача, которой нужен секрет, перечисляет его имя строкой `#MISE secrets=["KEY"]` ([agent-settings.md](../docs/agents/agent-settings.md), раздел «Секреты»).

Задача, которая вызывает `mise bootstrap repos` без путей, добавляет строку `#MISE env={MISE_IGNORED_CONFIG_PATHS="{{ xdg_config_home }}/mise"}`, как `clone` и `pull`. Без неё mise обходит и `[bootstrap.repos]` из глобального конфига, то есть личные репозитории разработчика.

При коммите задачу проверяет одноимённый шаг `shellcheck` в `hk.pkl`.

## Справка по задачам

Раздел собирает `mise generate task-docs` из шапок задач, руками его не правят. После правки шапки запустите `hk fix --all`, расхождение ловит шаг `mise-task-docs` в `hk.pkl`.

<!-- rumdl-disable -->
<!-- mise-tasks -->
## `agent`

- **Usage:** `agent`

Запустить Claude Code в корне метарепозитория со скиллами всех клонов

## `audit`

- **Usage:** `audit`

Проверить версии инструментов из mise.lock по базе уязвимостей OSV

## `check`

Проверить правила ast-grep и контракт из specs/ по клонам или по набору worktrees


- **Usage:** `check [branch]`

### Arguments
- **`[branch]`** — Ветка задачи: проверить её набор worktrees вместо repos/

## `clone`

- **Usage:** `clone`

Клонировать шаблоны из [bootstrap.repos] в repos/

## `lint`

- **Usage:** `lint`

Проверить тексты, workflow и настройки агента: rumdl, typos, arbitre, agnix, fnox scan

## `pull`

- **Usage:** `pull`

Обновить каждый клон в repos/ через git pull --rebase --autostash

## `setup`

- **Usage:** `setup`

Поставить git-хуки метарепозитория

## `status`

- **Usage:** `status`

Показать ветку, правки и незапушенные коммиты в клонах и worktrees

## `worktree`

Создать набор worktrees под задачу, по одному на каждый названный клон


- **Usage:** `worktree <branch> <repos>…`

### Arguments
- **`<branch>`** — Ветка задачи, одна на все клоны, например fix-lint-config
- **`<repos>…`** — Имена клонов в repos/, например nodejs-package typescript-package

## `worktree-remove`

Удалить набор worktrees, созданный задачей worktree


- **Usage:** `worktree-remove <branch>`

### Arguments
- **`<branch>`** — Ветка задачи, под которую создан набор
<!-- /mise-tasks -->
<!-- rumdl-enable -->

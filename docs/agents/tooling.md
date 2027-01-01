# Инструменты

Документ читается перед правкой `mise.toml`, `mise.lock`, `hk.pkl`, `sgconfig.yml` и задач.

## mise

`mise.toml` объявляет инструменты (`ast-grep`, `hk`, `fnox` и проверки текстов), список клонов в `[bootstrap.repos]`, проверки окружения в `[doctor.checks]`, источник секретов в `[secrets.fnox]` ([agent-settings.md](agent-settings.md)) и скиллы агента в `[skills]`. Задачи лежат файлами в `mise-tasks/`. Свежий клон готов после `mise run setup`, потому что `mise run` сам доставляет недостающие инструменты и записывает доверие конфигу. Минимальная версия mise задана в `min_version`.

Задачи выполняются с рабочим каталогом в корне метарепозитория, даже если `mise run` вызван из клона. Каталог вызова хранит `MISE_ORIGINAL_CWD`. Из клона видны все задачи метарепозитория, а одноимённая задача клона перекрывает нашу.

`mise run` из клона исполняет и `mise.toml` самого клона без вопроса. Остановить это можно переменной `MISE_PARANOID=config`, а `MISE_SAFE=1` запрещает запуск задач. Обе настройки глобальные и в `mise.toml` проекта не задаются.

В обратную сторону наследование тоже работает. Внутри клона действуют `[tools]` и `[settings]` метарепозитория, если клон их не переопределил. Поэтому в `[tools]` лежит только то, что нужно самому метарепозиторию для проверок и хуков. Инструмент для одной задачи объявляют в её шапке строкой `#MISE tools={...}`, тогда клоны его не получают.

Проверка окружения запускается командой `mise doctor project`. Проверка `hooks` ищет хуки hk `pre-commit` и `pre-push`, `clones` сверяет `repos/` со списком `[bootstrap.repos]`, а `clones-clean` ищет в клонах неразрешённые конфликты и забытый stash. `clones-clean` зависит от `clones` и без всех клонов помечается как `blocked`. Команды проверок идут из корня метарепозитория через шаблон `{{ config_root }}`, поэтому doctor работает и из клона. Проверка самих задач идёт командой `mise tasks validate`.

Задачи, которые меняют клоны (`clone`, `pull`, `worktree`, `worktree-remove`), объявляют в шапке `#MISE lock="repos-{{ config_root | hash(len=8) }}"`. Это одна блокировка файла ОС на корень метарепозитория, поэтому два агента, запустившие такие задачи разом, идут по очереди, а соседний метарепозиторий их не ждёт. Ожидание видно в выводе строкой `waiting for lock`, предел ожидания задаёт `mise run --lock-timeout`.

Все скиллы агента объявляет секция `[skills]`. Свой скилл лежит в `skills/` и подключается строкой `source = "path:skills/<имя>"`. Чужие сейчас это `hk-configure` и `hk-debug`, их подключает одна запись `hk` с `path = "skills/*"`, которая берёт все скиллы из `github:jdx/hk`. Mise скачивает их при `mise install`, закрепляет в `mise.lock` тег, коммит и контрольную сумму и ставит ссылки в `.agents/skills` на все скиллы, свои и чужие. Ссылки и `.mise-skills.json` mise записывает в `.git/info/exclude`, в коммит они не попадают. Ключ `version = "latest"` ведёт скилл по релизам, поэтому `mise lock --bump` двигает скиллы hk вместе с самим hk, а `mise lock --check` проверяет их вместе с инструментами. Секция пока экспериментальная, поэтому в `mise.toml` включено `experimental = true`. Сам hk тоже поставляет эти скиллы, поэтому у него в `[tools]` стоит `skills = false`, иначе mise предупреждает о дублях. Новый скилл добавляет `mise skills add <адрес каталога скилла на GitHub>`, после этого в записи меняют `ref` на `version = "latest"`, если у репозитория есть релизы.

## Версии

В `mise.toml` инструменты заданы как `latest`, а точные версии и контрольные суммы лежат в `mise.lock` для `linux-x64`, `linux-arm64` и `macos-arm64`. Замок даёт одинаковые версии у всех и в CI. Обновление идёт командой `mise lock --bump`, после неё запускают `mise run check`. Номера версии hk в `hk.pkl` нет, адреса `hk:/Config.pkl` и `hk:/Builtins.pkl` берут схему и встроенные шаги из самого hk. Отдельный `pkl` для этого не нужен. Шаг `mise-lock` в `hk.pkl` проверяет командой `mise lock --check`, что замок совпадает с `mise.toml`. Новую платформу добавляют ключом `--platform`. `mise-action` в CI видит замок и ставит инструменты с `--locked`.

`mise run audit` проверяет версии из замка по базе уязвимостей OSV командой `mise audit --no-global` и падает, если у инструмента есть известная уязвимость. Задаче нужна сеть, поэтому она идёт в CI, а не в хуках. Исправленную версию ставит `mise upgrade --vulnerable --bump`, затем `mise lock`.

## Клоны

Список клонов в `[bootstrap.repos]`, клонирует `mise run clone` (`mise bootstrap repos apply --skip-dirty`, готовые клоны не двигаются), обновляет `mise run pull` (`mise bootstrap repos exec` запускает `git pull --rebase --autostash` в каждом клоне, упавшие выводятся списком). Обе задачи исключают глобальный конфиг переменной `MISE_IGNORED_CONFIG_PATHS`. Без неё mise берёт и его `[bootstrap.repos]`, то есть задача проекта пошла бы по личным репозиториям разработчика. Правила и ограничения в [repos/README.md](../../repos/README.md), причина выбора в [ADR 0004](../adr/0004-clones-via-mise-bootstrap-repos.md).

## Git-хуки

hk главный раннер хуков и проверок ([dev-guardrails](https://github.com/mokevnin/dev-guardrails), раздел Git hooks). Уровней три. Быстрый `pre-commit` запускает шаги из `hk.pkl` на изменённых файлах, медленный `pre-push` проверяет проект целиком (`mise run lint`), а CI повторяет те же шаги командой `hk check --all`, потому что хук можно обойти.

Хуки ставит `mise run setup`, то есть `hk install --mise`, шаги описаны в `hk.pkl`. Ключ `--mise` пишет в хук `mise x -- hk`, и версии берутся из `mise.toml` и `mise.lock` независимо от PATH git-клиента. На Git 2.54 и новее hk записывает хук в git config репозитория (`hook.hk-pre-commit`, `hook.hk-pre-push`), а не файлом в `.git/hooks`. Если hk уже стоит глобально (`hk install --global`), локальная установка пропускается, и хуки работают из глобального конфига. Общий `core.hooksPath` не используется, потому что он переносит хуки одного репозитория на другие.

Хук метарепозитория работает только в его git. У клонов в `repos/` свой `.git` и свои хуки, поэтому коммит внутри клона наш хук не запускает. Это граница, на которой общая проверка клонов держится на задаче `mise run check`, а не на хуке.

Шаги в `hk.pkl`:

| Шаг | Когда срабатывает | Что делает |
| --- | --- | --- |
| `ast-grep-rules` | правится `ast-grep/` или `sgconfig.yml` | `ast-grep test --skip-snapshot-tests` |
| `shellcheck` | правится shell-скрипт, в том числе задача | встроенный шаг hk, `shellcheck` по изменённым файлам |
| `mise-validate` | правится `mise.toml` или `mise-tasks/` | `mise tasks validate --errors-only` |
| `mise-task-docs` | правится `mise-tasks/` | сверяет справку в `mise-tasks/README.md` с шапками задач, исправление `mise generate task-docs` |
| `mise-lock` | правится `mise.toml` или `mise.lock` | `mise lock --check`, без сети |
| `mise-fmt` | правится `mise.toml` | встроенный шаг hk, `mise fmt --check`, исправление `mise fmt` |
| `hk-validate` | правится `hk.pkl` | встроенный шаг hk, `hk validate --deny-warnings` |
| `lint` (`pre-push`) | перед push | `mise run lint` |

Проверка самого файла: `hk validate`. Запуск без коммита: `hk check --all`.

## ast-grep

Правила в `ast-grep/rules/`, тесты в `ast-grep/rule-tests/`, конфиг `sgconfig.yml`. Запуск по клонам идёт с `--no-ignore parent`, причина в [ast-grep/README.md](../../ast-grep/README.md).

Правило добавляют скиллом `add-ast-grep-rule`. Серьёзность `error` роняет `mise run check`, `warning` только печатает. Правило по умолчанию стоит делать `error`, а исключения выносить в `ignores`, иначе находки копятся и их перестают читать.

## Проверки текстов и настроек

`mise run lint` запускает четыре проверки из dev-guardrails и `fnox scan`. `rumdl` проверяет markdown, `.rumdl.toml` отключает MD013, потому что абзац пишется одной строкой. `typos` ищет опечатки, исключения лежат в `_typos.toml`. `arbitre` проверяет workflow, `.github/arbitre.yaml` разрешает ссылки на теги вместо хешей. `agnix` проверяет `AGENTS.md`, скиллы и настройки агента, с `--strict` предупреждения тоже дают ненулевой код. Установка `agnix` идёт через github-бэкенд mise из релизов `agent-sh/agnix`, в реестре mise его нет. `fnox scan` ищет секреты, записанные открытым текстом, и пропускает файлы из `.gitignore`, поэтому клоны не смотрит.

## CI

Workflow `.github/workflows/check.yml` ставит инструменты через `mise`, проверяет `mise.toml`, задачи и `hk.pkl` командой `hk check --all`, запускает `mise run lint`, клонирует шаблоны и запускает `mise run check`. Он идёт на push в `main` и на pull request, расписания у него нет. Новый запуск на ту же ветку отменяет предыдущий, а время ограничено десятью минутами. Скиллы агента CI не скачивает (`MISE_SKILLS_FETCH`), а кеш инструментов сохраняет только запуск на `main`, потому что кеш из pull request другим запускам не виден.

## Источник тулов

Тулы и общие проверки берутся из [mokevnin/dev-guardrails](https://github.com/mokevnin/dev-guardrails).

## Что не подключено

Нет релизного процесса, метарепозиторий ничего не публикует. Нет проверки Conventional Commits хуком, правило записано в `AGENTS.md` и подтверждается человеком при коммите.

# Frontend flow для Codex

8 агентов для frontend-разработки: согласование плана → реализация → проверка UI через Playwright MCP → независимое ревью → исправления → тексты коммита/MR.

## Установка

Нужны Codex с поддержкой пользовательских агентов, навыков, MCP и lifecycle hooks, доступ к моделям ниже, Python 3.11+, Node.js 22+ и `npx` в PATH.

Для GPT-6.1 Terra через CLI нужен Codex CLI 0.159.0 или новее; доступность моделей также зависит от аккаунта и клиента ([требования OpenAI](https://learn.chatgpt.com/docs/models)).

```sh
git clone https://github.com/alekseiTurl/frontend-flow.git
cd frontend-flow
python scripts/install.py --dry-run --configure-playwright
python scripts/install.py --configure-playwright
```

В Windows вместо `python` можно использовать `py -3`, на macOS/Linux — `python3`. Установка выполняется в `CODEX_HOME` или `~/.codex` и сохраняет сторонние настройки.

После установки разрешите хук через `/hooks` в Codex CLI и начните новый чат. Для UI-проверок нужны запускаемый проект и доступные инструменты Playwright MCP; установка не запускает сервер и не загружает браузеры.

[Подробная установка, обновление и настройка](docs/installation.md).

## Обновление установленного frontend-flow

Откройте терминал в ранее клонированной папке `frontend-flow`. Если в ней есть собственные изменения, сохраните их перед переключением ветки и обновлением. Если папка не сохранилась, клонируйте репозиторий по инструкции выше; повторять первоначальную установку не нужно.

Получите свежую версию и посмотрите список файлов, которые будут обновлены:

```sh
git switch main
git pull --ff-only origin main
python scripts/install.py --dry-run --overwrite --configure-playwright
```

После проверки списка и собственных правок в установленных файлах примените обновление:

```sh
python scripts/install.py --overwrite --configure-playwright
```

Используйте тот же каталог назначения, что при установке: `CODEX_HOME` или `~/.codex`; для нестандартного пути добавьте `--codex-home "/path/to/.codex"` к обеим командам установщика. Если ранее устанавливали общие правила ответов, добавьте к обеим командам `--install-style`.

Заменённые файлы сохраняются в `<CODEX_HOME>/frontend-flow-backups/<timestamp>/`. Сторонние настройки и существующая конфигурация Playwright сохраняются. `--overwrite` также обновляет прежнюю команду хука той же установленной копии frontend-flow, если остальные параметры совпадают с шаблоном. Хуки другой установки и изменённые вручную параметры требуют [ручной проверки](docs/installation.md). После обновления проверьте хук через `/hooks` в Codex CLI и начните новый чат. Если в нём остались старые модели или инструкции, перезапустите Codex.

## Использование

`@FF` запускает полный процесс, `@FW` — только Writer.

```text
@FF Добавь фильтрацию товаров. Критерии готовности: ...
@FF Исправь баг: [шаги]. Ожидаю: [результат]. Сейчас: [ошибка].
@FF Продолжи сохранённую задачу по фильтрации.
@FW Подготовь сообщение коммита и описание MR по текущим изменениям.
```

Изменения кода начинаются после согласования плана. При изменении интерфейса обязательна проверка UI. Коммиты, push, публикация MR и deploy требуют поручения пользователя.

[Процесс, отдельные вызовы, продолжение и завершение задач](docs/frontend-flow.md).

## Агенты

| Агент | Модель / усилие |
| --- | --- |
| Architect (`frontend_architect`) | `gpt-6.2-astra / xhigh` |
| **Junior Dev** (`junior_dev`) | `gpt-6-luna / high` |
| **Middle Dev** (`middle_dev`) | `gpt-6.1-terra / high` |
| **Senior Dev** (`senior_dev`) | `gpt-6.2-sol / xhigh` |
| Bugfixer (`frontend_bugfixer`) | `gpt-6.2-sol / xhigh` |
| Tester (`frontend_tester`) | `gpt-6.1-terra / high` |
| Reviewer (`frontend_reviewer`) | `gpt-6.2-sol / xhigh` |
| Writer (`frontend_writer`) | `gpt-6-luna / medium` |

Сетка отдаёт рутинные задачи Luna, локальную реализацию и UI-проверки — Terra, сложную разработку и ревью — Sol, планирование — Astra. Экономия учитывает повторные попытки и общий контекст; обязательные проверки сохраняются. [Обоснование выбора и тарифы](docs/frontend-flow.md).

## Разработка комплекта

Metadata ролей — [agents/roles.json](agents/roles.json), инструкции — [references](skills/frontend-flow/references). После их изменения выполните `python scripts/generate_agents.py`. При смене моделей синхронизируйте таблицы в README, [SKILL.md](skills/frontend-flow/SKILL.md) и [инструкции](docs/frontend-flow.md), а также ролевые references.

```sh
python scripts/generate_agents.py --check
python scripts/validate.py
python -m unittest discover -s tests -p "test_*.py" -v
node --test tests/flow.test.cjs
```

Тесты установки используют временные каталоги. [Использованные сторонние материалы](THIRD_PARTY_NOTICES.md).

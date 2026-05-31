# Лабораторная работа 5: pre-commit

Проект: `brungardt-precommit`.

## Что такое pre-commit

`pre-commit` автоматизирует проверки перед созданием коммита: форматирование,
линтинг, проверку конфигураций, синхронизацию lock-файлов и другие правила
качества. Это помогает находить ошибки раньше, поддерживать единый стиль кода и
уменьшать количество ручных замечаний при командной разработке.

## Использованные хуки

| Хук | Назначение |
| --- | --- |
| `check-added-large-files` | Не дает случайно добавить в репозиторий большие файлы. |
| `check-toml` | Проверяет корректность TOML-файлов. |
| `check-yaml` | Проверяет корректность YAML-файлов. |
| `end-of-file-fixer` | Добавляет корректный перевод строки в конце файлов. |
| `trailing-whitespace` | Удаляет лишние пробелы в конце строк. |
| `validate-pyproject` | Проверяет структуру и корректность `pyproject.toml`. |
| `uv-lock` | Проверяет, что `uv.lock` синхронизирован с `pyproject.toml`. |
| `ruff-check` | Запускает линтер Ruff и автоматически исправляет доступные нарушения. |
| `ruff-format` | Форматирует Python-код через Ruff. |
| `ty-check` | Выполняет статическую проверку типов через `ty`. |
| `commitizen` | Проверяет сообщения коммитов на формат Conventional Commits. |
| `python-compile` | Собственный локальный хук: проверяет, что Python-файлы компилируются. |

## Демонстрация работы

Ошибка проверки типов:

![ty-check error](docs/screenshots/ty-error.png)

Отклоненный коммит с некорректным сообщением:

![commitizen error](docs/screenshots/commitizen-error.png)

Успешный запуск всех хуков:

![all hooks passed](docs/screenshots/all-hooks-pass.png)

## Установка и использование

1. Установить `uv`: <https://docs.astral.sh/uv/>.
2. Склонировать репозиторий:

   ```powershell
   git clone https://github.com/vacek225/python_lab_5.git
   cd python_lab_5
   ```

3. Создать окружение и установить зависимости:

   ```powershell
   uv venv
   uv sync --dev
   ```

4. Установить git-хуки:

   ```powershell
   uv run pre-commit install
   uv run pre-commit install --hook-type commit-msg
   ```

5. Запустить проверку всех файлов вручную:

   ```powershell
   uv run pre-commit run --all-files
   ```

После установки хуки будут запускаться автоматически при коммитах.

## История выполнения

```text
0bcb6cc feat: добавлен локальный хук проверки компиляции Python
39811b7 feat: добавлен локальный хук commitizen для проверки сообщений
cff135d feat: добавлен локальный хук ty-check
a34dfa9 feat: добавлены хуки validate-pyproject, uv-lock, ruff
4cfd7e9 init: добавлен pre-commit с базовыми хуками
```

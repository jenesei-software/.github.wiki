# Общие файлы репозиториев

Каждый репозиторий организации несёт один и тот же набор служебных файлов. Файлы живут в репозитории [`.github`](https://github.com/jenesei-software/.github) и копируются в остальные репозитории **байт-в-байт**. Если нужно поменять правило — правится файл в `.github`, затем раздаётся по репозиториям.

| Файл | Что задаёт |
| --- | --- |
| `.gitattributes` | LF для всех текстовых файлов, явный список бинарных расширений |
| `.editorconfig` | utf-8, LF, финальный перевод строки, 2 пробела, ширина 120 |
| `.agents/rules/git-commits.md` | правила сообщений коммитов (Conventional Commits + ID задачи из имени ветки) |
| `.vscode/settings.json` | инструкция для Copilot генерировать коммит по `.agents/rules/git-commits.md` |
| `.nvmrc` | `24.8.0` — тот же Node, что в общих workflow |
| `LICENSE` | MIT для всего, что публикуется в реестр |
| `AGENTS.md` | инструкции для агентов: команды, стек, запреты |

## Пакетный менеджер

Репозиторий объявляет `packageManager` в `package.json`, а lock-файл ровно один:

* `npm` — `package-lock.json`;
* `yarn` — `yarn.lock` + `packageManager: yarn@1.22.22`;
* `pnpm` — `pnpm-lock.yaml` + `packageManager: pnpm@<version>`.

Общий workflow ставит зависимости тем менеджером, который передан в `package_manager`, поэтому несовпадение менеджера и lock-файла ломает релиз.

## Приватные пакеты

Репозиторий, который ставит `@jenesei-software/*`, передаёт в общий workflow `github_packages_scope: "true"` и держит локальный `.npmrc`:

```plaintext
//npm.pkg.github.com/:_authToken=your_token
@jenesei-software:registry=https://npm.pkg.github.com/
```

Токен в репозиторий не коммитится: `.npmrc` попадает в `.gitignore`.

## Скрипт `check`

У каждого репозитория есть скрипт `check` — он запускается перед релизом. Канон:

```json
"check": "biome check src && tsc -p tsconfig.json"
```

Допустимы свои наборы путей и флаг `tsc`, важно только имя скрипта.

## Переменные окружения

* `.env.template` — единственный коммитимый файл с описанием ключей;
* `.env` и `.env.*` — в `.gitignore`, значения задаёт платформа деплоя.

## Версия в README

Блок `## 🚀 ACTUAL VERSIONS` необязателен. Его добавляет и перезаписывает `setup-release`, только если репозиторий передал `update_readme_versions: "true"`; по умолчанию блок не пишется. Отдельные бейджи с версией не нужны в любом случае.

# Использование Changelog

`CHANGELOG.md` генерируется в пайплайне, отдельного скрипта в `package.json` для этого не нужно.

## Как это работает

1. Коммиты пишутся в формате Conventional Commits (см. [Usage-Commitizen](Usage-Commitizen)).
2. Workflow `release-app` или `release-library` перед созданием тега запускает `conventional-changelog-cli` и добавляет `CHANGELOG.md` в version commit.
3. Тот же файл попадает в тело GitHub Release.

## Пресет

Задаётся входом `changelog_preset`, по умолчанию `angular`. Пустое значение отключает генерацию — тогда релиз создаётся с заметками, которые GitHub собирает сам через `--generate-notes`.

## Если нужно перегенерировать локально

Генерация полностью переписывает `CHANGELOG.md` по всем тегам, поэтому отдельный скрипт в репозитории не нужен. Разовая проверка:

```bash
npx conventional-changelog-cli -p angular -i CHANGELOG.md -s
```
# Описание глобальных Workflows

Общая схема: одна ветка `main`, одна версия в `package.json`, релиз = GitHub Release с тегом `v<version>`.

Версия только растёт. Ни суффикса имени ветки, ни счётчика сборки — версия остаётся валидным semver.

Приложения в пайплайне **не собираются**: сборкой каждого окружения занимается платформа деплоя, у которой свои переменные. Библиотеки собираются в пайплайне, потому что реестру нужен артефакт.

## Setup Version ([setup-version.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/setup-version.yml))

Общий шаг, который вызывают оба деплоя:

1. ставит зависимости выбранным package manager;
2. запускает `check_command`, если скрипт с таким именем есть в `package.json` (иначе предупреждение и продолжение);
3. генерирует `CHANGELOG.md` через `conventional-changelog-cli` с пресетом `changelog_preset`;
4. считает новую версию от версии в `package.json` по `version_type` и коммитит её вместе с changelog;
5. публикует GitHub Release на теге `v<version>`.

Если тег уже существует, workflow падает до любых изменений в репозитории.

`version_type`: `major`, `minor`, `patch` или `none`. `none` переиспользует текущую версию — этим перезаливают сломанный релиз.

`explicit_version` перекрывает `version_type`, когда нужно задать конкретную версию, например первый релиз после перехода на новую схему.

## Deploy Node ([deploy-node.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/deploy-node.yml))

Для приложений. Только версия и релиз, без сборки.

```yml
name: deploy-node

on:
  workflow_dispatch:
    inputs:
      version_type:
        description: "Version bump"
        required: false
        default: "none"
        type: choice
        options:
          - none
          - major
          - minor
          - patch
      explicit_version:
        description: "Explicit version, overrides version_type"
        required: false
        type: string
      package_manager:
        description: "Package manager"
        required: false
        default: "npm"
        type: choice
        options:
          - npm
          - yarn
          - bun
          - pnpm
      check_command:
        description: "Check command, empty skips checks"
        required: false
        default: "check"
        type: string
      changelog_preset:
        description: "conventional-changelog preset, empty disables changelog"
        required: false
        default: "angular"
        type: string

jobs:
  release:
    uses: jenesei-software/.github/.github/workflows/deploy-node.yml@main
    with:
      version_type: ${{ inputs.version_type }}
      explicit_version: ${{ inputs.explicit_version }}
      package_manager: ${{ inputs.package_manager }}
      check_command: ${{ inputs.check_command }}
      changelog_preset: ${{ inputs.changelog_preset }}
    secrets:
      ACCESS_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Deploy Library ([deploy-library.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/deploy-library.yml))

Для библиотек. Версия, сборка, публикация, релиз.

1. `setup-version` — версия, changelog, релиз;
2. `setup-build` — сборка, артефакт загружается через `artifact-build`;
3. `publish` — скачивает артефакт и публикует пакет в GitHub Packages, npm или оба реестра, предварительно проверяя, не вышла ли такая версия раньше.

Если `NPM_TOKEN` пустой, публикация в npmjs.org пропускается с предупреждением, GitHub Packages при этом работает.

```yml
name: deploy-library

on:
  workflow_dispatch:
    inputs:
      registry_type:
        description: "Registry type"
        required: false
        default: "all"
        type: choice
        options:
          - npm
          - github
          - all
      version_type:
        description: "Version bump"
        required: false
        default: "patch"
        type: choice
        options:
          - major
          - minor
          - patch
          - none
      explicit_version:
        description: "Explicit version, overrides version_type"
        required: false
        type: string
      package_manager:
        description: "Package manager"
        required: false
        default: "npm"
        type: choice
        options:
          - npm
          - yarn
          - bun
          - pnpm
      build_folder:
        description: "Build output folder shipped in the package"
        required: false
        default: "build"
        type: string
      build_command:
        description: "Build command, defaults to build"
        required: false
        default: ""
        type: string
      check_command:
        description: "Check command, empty skips checks"
        required: false
        default: "check"
        type: string
      changelog_preset:
        description: "conventional-changelog preset, empty disables changelog"
        required: false
        default: "angular"
        type: string

jobs:
  release:
    uses: jenesei-software/.github/.github/workflows/deploy-library.yml@main
    with:
      version_type: ${{ inputs.version_type }}
      explicit_version: ${{ inputs.explicit_version }}
      package_manager: ${{ inputs.package_manager }}
      registry_type: ${{ inputs.registry_type }}
      build_folder: ${{ inputs.build_folder }}
      build_command: ${{ inputs.build_command }}
      check_command: ${{ inputs.check_command }}
      changelog_preset: ${{ inputs.changelog_preset }}
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_CYRILSTRONE_TOKEN }}
      ACCESS_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Setup Build ([setup-build.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/setup-build.yml))

Используется только `deploy-library`. Ставит зависимости, выполняет `build_command` (либо `build`, если он пуст) и загружает папку `build_folder` как artifact `artifact-build`.

## Проверки перед релизом

Каждый репозиторий публикует один и тот же скрипт:

```json
"check": "biome check src && tsc --noEmit"
```

Если скрипта нет, workflow пропустит шаг с предупреждением — так репозиторий подключается к пайплайну добавлением одной строки.
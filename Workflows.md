# Описание глобальных Workflows

Общая схема: одна ветка `main`, одна версия в `package.json`, релиз = GitHub Release с тегом `v<version>`.

Версия только растёт. Ни суффикса имени ветки, ни счётчика сборки — версия остаётся валидным semver.

Приложения в пайплайне **не собираются**: сборкой каждого окружения занимается платформа деплоя, у которой свои переменные. Библиотеки собираются в пайплайне, потому что реестру нужен артефакт.

## Setup Release ([setup-release.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/setup-release.yml))

Общий шаг, который вызывают оба деплоя:

1. ставит зависимости выбранным package manager;
2. запускает `check_command`, если скрипт с таким именем есть в `package.json` (иначе предупреждение и продолжение);
3. генерирует `CHANGELOG.md` через `conventional-changelog-cli` с пресетом `changelog_preset`;
4. считает новую версию от версии в `package.json` по `version_type` и коммитит её вместе с changelog;
5. при `update_readme_versions: "true"` перезаписывает блок `## 🚀 ACTUAL VERSIONS` в `README.md` на вышедший тег;
6. публикует GitHub Release на теге `v<version>`.

Если тег уже существует, workflow падает до любых изменений в репозитории.

Базовый Node — `24.x`, у каждого репозитория та же версия в `.nvmrc`.

`version_type`: `major`, `minor`, `patch` или `none`. `none` переиспользует текущую версию — этим перезаливают сломанный релиз.

`explicit_version` перекрывает `version_type`, когда нужно задать конкретную версию, например первый релиз после перехода на новую схему.

`github_packages_scope` направляет scope `@jenesei-software` в GitHub Packages вместо npmjs.org. Включайте `"true"` в любом репозитории, который ставит пакеты `@jenesei-software/*`.

`update_readme_versions` включает перезапись блока `## 🚀 ACTUAL VERSIONS` в `README.md`. По умолчанию `"false"`: тег уже есть в GitHub Release и в `package.json`, а шаблоны не должны начинаться с блока-заглушки. Включайте `"true"` только в репозитории, где версия в README действительно нужна.

## Release App ([release-app.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/release-app.yml))

Для приложений. Только версия и релиз, без сборки.

```yml
name: release-app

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
      github_packages_scope:
        description: "Route the @jenesei-software scope to GitHub Packages"
        required: false
        default: "false"
        type: string

jobs:
  release:
    uses: jenesei-software/.github/.github/workflows/release-app.yml@main
    with:
      version_type: ${{ inputs.version_type }}
      explicit_version: ${{ inputs.explicit_version }}
      package_manager: ${{ inputs.package_manager }}
      check_command: ${{ inputs.check_command }}
      changelog_preset: ${{ inputs.changelog_preset }}
      github_packages_scope: ${{ inputs.github_packages_scope }}
    secrets:
      ACCESS_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Release Library ([release-library.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/release-library.yml))

Для библиотек. Версия, сборка, публикация, релиз.

1. `setup-release` — версия, changelog, релиз;
2. `setup-build` — сборка, артефакт загружается через `artifact-build`;
3. `publish` — скачивает артефакт и публикует пакет в GitHub Packages, npm или оба реестра, предварительно проверяя, не вышла ли такая версия раньше.

Если `NPM_TOKEN` пустой, публикация в npmjs.org пропускается с предупреждением, GitHub Packages при этом работает.

```yml
name: release-library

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
      github_packages_scope:
        description: "Route the @jenesei-software scope to GitHub Packages"
        required: false
        default: "false"
        type: string

jobs:
  release:
    uses: jenesei-software/.github/.github/workflows/release-library.yml@main
    with:
      version_type: ${{ inputs.version_type }}
      explicit_version: ${{ inputs.explicit_version }}
      package_manager: ${{ inputs.package_manager }}
      registry_type: ${{ inputs.registry_type }}
      build_folder: ${{ inputs.build_folder }}
      build_command: ${{ inputs.build_command }}
      check_command: ${{ inputs.check_command }}
      changelog_preset: ${{ inputs.changelog_preset }}
      github_packages_scope: ${{ inputs.github_packages_scope }}
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_CYRILSTRONE_TOKEN }}
      ACCESS_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Setup Build ([setup-build.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/setup-build.yml))

Используется только `release-library`. Ставит зависимости, выполняет `build_command` (либо `build`, если он пуст) и загружает папку `build_folder` как artifact `artifact-build`.

## Проверки перед релизом

Каждый репозиторий публикует один и тот же скрипт:

```json
"check": "biome check src && tsc -p tsconfig.json"
```

Точный набор путей и флаг `tsc` (`-p tsconfig.json`, `-p tsconfig.build.json` или `--noEmit`) может отличаться: workflow важно только то, что скрипт называется `check` и завершается с нулевым кодом.

Если скрипта нет, workflow пропустит шаг с предупреждением — так репозиторий подключается к пайплайну добавлением одной строки.

Важно: если workflow объявляет блок `permissions:`, все неперечисленные права обнуляются. Поэтому к `contents: write` обязательно добавляется `packages: read`, иначе `npm ci` перестаёт читать зависимости с GitHub Packages и падает с `403 Permission installation not allowed to Read organization package`.

## Deploy Storybook ([deploy-storybook.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/deploy-storybook.yml))

Живёт не в `.github`, а в самом репозитории: Storybook публикуется через GitHub Pages, а не через общий пайплайн.

Триггер — публикация релиза:

```yml
on:
  release:
    types: [published]
```

Нужны права `pages: write` и `id-token: write`, окружение `github-pages`. Артефакт берётся из `build-storybook`, а не `storybook-static`.

Отдельной ветки `storybook` больше нет. В `main` Storybook собирает `release-library` общим шагом, а на Pages выкладывает этот workflow.

Ручная настройка в репозитории, которую нельзя сделать через API: Settings → Pages → Source должен быть переключён с `legacy` на `GitHub Actions`. До этого переключения задеплоенная документация останется на старом адресе.
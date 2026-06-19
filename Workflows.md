# Описание глобальных Workflows

## Deploy Node ([deploy-node.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/deploy-node.yml))

- Собирает node-проект и деплоит результат в отдельную ветку `build_<branch>`.
- Считает новую версию через `setup-version.yml`, обновляет `package.json` и `.env`, создает version commit и тег `v<version>`.
- Сборка выполняется через `setup-build.yml` и загружается обратно как artifact.
- Команду сборки можно передать через `build_command`. Если она пустая, используется `build:<branch>`.
- Поддерживает `npm`, `yarn`, `bun`, `pnpm`; по умолчанию используется `npm`.
- Через `build_runner` можно выбрать runner для сборки.
- Через `add_lfs` можно включить настройку Git LFS перед деплоем.
- Через `run_changelog` можно включить генерацию `CHANGELOG.md` перед version commit.

### Changelog

Если `run_changelog: true`, workflow вызывает `setup-changelog.yml`.

`setup-changelog.yml`:

- проверяет наличие `scripts.changelog` в `package.json`;
- устанавливает зависимости выбранным package manager;
- при необходимости ставит `conventional-changelog-cli` глобально;
- запускает `npm/yarn/bun/pnpm run changelog`;
- передает `CHANGELOG.md` в deploy job через artifact;
- добавляет `CHANGELOG.md` в version commit, если файл был создан или изменен.

Пример script:

```json
{
  "scripts": {
    "changelog": "conventional-changelog -p eslint -i CHANGELOG.md -s -r 0"
  }
}
```

### Пример использования

```yml
name: deploy-node

on:
  workflow_dispatch:
    inputs:
      build_folder:
        description: "Build output folder"
        required: false
        default: "build"
        type: string
      env_property:
        description: "Environment property"
        required: false
        default: "VITE_APP_VERSION"
        type: string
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
      build_command:
        description: "Build command"
        required: false
        default: ""
        type: string
      build_runner:
        description: "Build runner"
        required: false
        default: "ubuntu-latest"
        type: string
      add_branch_name:
        description: "Add branch name"
        required: false
        type: boolean
        default: true
      add_build_number:
        description: "Add build number"
        required: false
        type: boolean
        default: true
      add_lfs:
        description: "Setup Git LFS"
        required: false
        type: boolean
        default: false
      run_changelog:
        description: "Run changelog"
        required: false
        type: boolean
        default: false

jobs:
  call-publisher:
    uses: jenesei-software/.github/.github/workflows/deploy-node.yml@main
    with:
      build_folder: ${{ inputs.build_folder }}
      env_property: ${{ inputs.env_property }}
      version_type: ${{ inputs.version_type }}
      package_manager: ${{ inputs.package_manager }}
      build_command: ${{ inputs.build_command }}
      build_runner: ${{ inputs.build_runner }}
      add_branch_name: ${{ inputs.add_branch_name }}
      add_build_number: ${{ inputs.add_build_number }}
      add_lfs: ${{ inputs.add_lfs }}
      run_changelog: ${{ inputs.run_changelog }}
    secrets:
      ACCESS_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## Deploy Library ([deploy-library.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/deploy-library.yml))

- Собирает npm-библиотеку и публикует ее в GitHub Packages, npm или оба реестра сразу.
- Считает новую версию через `setup-version.yml`, обновляет `package.json` и `.env`, создает version commit и тег `v<version>`.
- Перед публикацией проверяет, есть ли такая версия в выбранных реестрах.
- Публикует пакет только если версия еще не опубликована.
- Сборка выполняется через `setup-build.yml` и загружается обратно как artifact.
- Команду сборки можно передать через `build_command`. Если она пустая, используется `build:<branch>`.
- Поддерживает `npm`, `yarn`, `bun`, `pnpm`; по умолчанию используется `npm`.
- Через `run_changelog` можно включить генерацию `CHANGELOG.md` перед version commit.

### Changelog

Для библиотек используется тот же `setup-changelog.yml`, что и для node-деплоя.

Если `run_changelog: true` и в `package.json` есть `scripts.changelog`, workflow сгенерирует `CHANGELOG.md`, скачает его в publish job и добавит в version commit перед созданием тега.

### Пример использования

```yml
name: deploy-library

on:
  workflow_dispatch:
    inputs:
      build_folder:
        description: "Build output folder"
        required: false
        default: "build"
        type: string
      env_property:
        description: "Environment property"
        required: false
        default: "VITE_APP_VERSION"
        type: string
      registry_type:
        description: "Registry type"
        required: true
        default: "github"
        type: choice
        options:
          - npm
          - github
          - all
      version_type:
        description: "Version bump"
        required: true
        default: "patch"
        type: choice
        options:
          - major
          - minor
          - patch
          - none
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
      build_command:
        description: "Build command"
        required: false
        default: ""
        type: string
      run_changelog:
        description: "Run changelog"
        required: false
        type: boolean
        default: false

jobs:
  call-publisher:
    uses: jenesei-software/.github/.github/workflows/deploy-library.yml@main
    with:
      build_folder: ${{ inputs.build_folder }}
      env_property: ${{ inputs.env_property }}
      registry_type: ${{ inputs.registry_type }}
      version_type: ${{ inputs.version_type }}
      package_manager: ${{ inputs.package_manager }}
      build_command: ${{ inputs.build_command }}
      run_changelog: ${{ inputs.run_changelog }}
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_CYRILSTRONE_TOKEN }}
      ACCESS_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

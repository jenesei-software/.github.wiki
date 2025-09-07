# Описание глобальных Workflows

## Deploy Node ([deploy-node.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/deploy-node.yml))

- Автоматическая сборка фронтенд-проекта.
- Выполняет клонирование репозитория, установку зависимостей, сборку проекта для текущей ветки и деплой в отдельную ветку (`build_<branch>`).
- Выбор `npm`, `yarn`, `bun`, `pnpm`, по умолчанию `npm`.
- Поддерживает автоматическое обновление версии (major, minor, patch) и работу с приватными пакетами GitHub Packages.

- Пример использования:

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
          description: "Environment property to set version in .env file, e.g., VITE_APP_VERSION"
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
        add_branch_name:
          description: 'Add branch name to version'
          required: false
          type: boolean
          default: true
        add_build_number:
          description: 'Add build number to version'
          required: false
          type: boolean
          default: true
  jobs:
    call-publisher:
      uses: jenesei-software/.github/.github/workflows/deploy-node.yml@main
      with:
        build_folder: ${{ inputs.build_folder }}
        env_property: ${{ inputs.env_property }}
        version_type: ${{ inputs.version_type }}
        package_manager: ${{ inputs.package_manager }}
        add_branch_name: ${{ inputs.add_branch_name }}
        add_build_number: ${{ inputs.add_build_number }}
      secrets:
        ACCESS_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN  }}
  ```

---

## Deploy Library ([deploy-library.yml](https://github.com/jenesei-software/.github/blob/main/.github/workflows/deploy-library.yml))

- Публикация npm-библиотеки в выбранный реестр: GitHub Packages, npm или оба сразу.
- Выполняет автоматический bump версии, пушит теги и коммиты, проверяет наличие версии в реестрах и публикует пакет только если версия ещё не опубликована.
- Поддерживает работу с приватными пакетами и опциональный токен для публикации в npm.
- Выбор `npm`, `yarn`, `bun`, `pnpm`, по умолчанию `npm`.
- Пример использования:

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
          description: "Environment property to set version in .env file, e.g., VITE_APP_VERSION"
          required: false
          default: "VITE_APP_VERSION"
          type: string
        registry_type:
          description: "Registry type"
          required: true
          default: "npm"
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

  jobs:
    call-publisher:
      uses: jenesei-software/.github/.github/workflows/deploy-library.yml@main
      with:
        build_folder: ${{ inputs.build_folder }}
        env_property: ${{ inputs.env_property }}
        registry_type: ${{ inputs.registry_type }}
        version_type: ${{ inputs.version_type }}
        package_manager: ${{ inputs.package_manager }}
      secrets:
        NPM_TOKEN: ${{ secrets.NPM_CYRILSTRONE_TOKEN }}
        ACCESS_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN  }}
  ```

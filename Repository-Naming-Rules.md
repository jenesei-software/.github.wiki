# Правила наименования репозиториев

## ⚛️ **WEB**

Формат: `jenesei-[project-name]-[platform]`  
- `platform` может быть: `web`, `android`, `ios`, `android-ios` и другие.

**Примеры:**
- `jenesei-mail-web`
- `jenesei-id-web`
- `jenesei-br-back`

---

## 📋 **Template**

Формат: `jenesei-template-[type]-[tech]`  
- `type` может быть: `project`, `library`  
- `tech` может быть: `react`, `typescript`, и другие.

Для шаблонов проектов на одной технологии вариант рендеринга выносится в суффикс:

Формат: `jenesei-template-project-[tech]-[render]`  
- `render` может быть: `spa` (клиентский рендеринг, статика), `ssr` (серверный рендеринг).

**Примеры:**
- `jenesei-template-project-react-spa`
- `jenesei-template-project-react-ssr`
- `jenesei-template-library-ui-react`
- `jenesei-template-library-functional`

---

## 👓 **Library**

Формат: `jenesei-[type]-[tech]`  
- `type` может быть: `ui`, `functional` и другие.  
- `tech` может быть: `react`, `typescript`, и другие.

**Примеры:**
- `jenesei-ui-react`

---

## 👓 **Project library**

Формат: `jenesei-[project-name]-[platform]-[other]`  
- `platform` может быть: `web`, `android`, `ios`, `android-ios` и другие.

**Примеры:**
- `jenesei-id-web-api`

---

## 🪇 **Back**

Формат: `jenesei-[project-name]-[tech]`  
- `tech` может быть: `nest`, `express`, `back` и другие.

**Пример:**
- `jenesei-mail-nest`
- `jenesei-br-back`

---

## 🧩 **VS Code extension**

Формат: `vscode-[tool-name]`

**Примеры:**
- `vscode-nvm-manager`
- `vscode-project-manager-hub`

---

## 🖥 **Desktop и утилиты**

Формат: `[product-name]`, когда платформа в имени не нужна.

**Пример:**
- `gearhub`

---

## 📜 **Скрипты и ассеты**

Формат: `[scope]-scripts` для наборов скриптов и `jenesei-[project-name]-assets` для ассетов.

**Примеры:**
- `ubuntu-scripts`
- `windows-scripts`
- `jenesei-id-assets`

---

## 📁 Имя локальной папки

Папка локального чекаута совпадает с именем репозитория на GitHub. При расхождении переименовывается папка, а не репозиторий: имя репозитория зашито в ссылки, бейджи и identity расширений Visual Studio Marketplace.

---

## ⚠️ Осознанные исключения

* **VS Code extension.** `name` в `package.json` — это identity расширения в Marketplace (`jenesei-software.<name>`), а не имя репозитория: `vscode-nvm-manager` → `nvm-manager`, `vscode-project-manager-hub` → `project-manager-hub`. После первой публикации менять его нельзя, иначе расширение теряет историю и обновления. Репозитории при этом названы по формату `vscode-[tool-name]`.
* **Шаблоны.** В `jenesei-template-library-*` имя пакета — плейсхолдер `@jenesei-software/library-name`, в `jenesei-template-vscode-extension` — `extension-template`. Заголовок README у шаблонов тоже плейсхолдер (`# library-name`), его заменяют при создании библиотеки.
* **Заголовок README.** У заголовка H1 приоритет — читаемое имя продукта: `Jenesei ID - authorization service`, `Jenesei Template for React Project`. Требование «совпадать с именем репозитория» относится к папке, remote и упоминаниям внутри README, а не к H1.

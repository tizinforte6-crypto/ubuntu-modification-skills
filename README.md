# Ubuntu Modification Skills / Навыки модификации Ubuntu

[English](#english) | [Русский](#русский)

---

## English

**Ubuntu Modification Skills** is a modular set of agent skills for DeepSeek Harness that guides the development, building, testing, application, and maintenance of modifications **only for Ubuntu**.

This repository contains the skill definitions themselves (`SKILL.md` files, references, and templates). It does not modify an installed Ubuntu system; it instructs an AI agent on how to safely plan and execute such changes.

### Features

- **Modular Architecture**: A central router (`ubuntu-system-development`) loads only the specific skills needed for a task, saving context tokens.
- **Safety First**: Defaults to `plan` mode (read-only analysis). `assisted` and `autonomous` modes require explicit user request.
- **Version Gating**: Enforces checking exact Ubuntu release and component versions (GNOME, Mutter, GTK, Wayland, etc.) against official sources before proceeding. Stops on unknown compatibility.
- **Passive Registry**: Describes a JSON-based registry at `/var/lib/ubuntu-modifications/registry/` for tracking applied changes without auto-applying or repairing them.
- **GNOME Settings Integration**: Guides the creation of read-only panels in GNOME Settings to view modification status.
- **Update Awareness**: Strategies for preserving patches and configurations across Ubuntu upgrades.

### Included Skills

| Skill | Description |
| :--- | :--- |
| `ubuntu-system-development` | Main router for intake, gating, and routing. |
| `ubuntu-compatibility` | Version verification and official source checking. |
| `ubuntu-source-development` | Source fetching, worktrees, and patch series management. |
| `ubuntu-build-test` | Building `.deb` packages and running tests in isolation. |
| `ubuntu-modification-upgrades` | Migrating modifications across system updates. |
| `ubuntu-system-operations` | Applying changes with bounded privileges and backups. |
| `ubuntu-rollback` | Restoring state after failures. |
| `gnome-desktop-development` | GNOME Shell, extensions, and desktop behavior. |
| `gnome-settings-development` | Custom panels and GSettings integration. |
| `window-management-development` | Mutter, Wayland, and window rules. |
| `file-manager-development` | Nautilus, GVfs, and MIME handling. |
| `terminal-development` | GNOME Terminal/Ptyxis profiles and shell integration. |
| `network-development` | NetworkManager, netplan, and connectivity. |
| `processes-services-development` | systemd units and service lifecycle. |
| `power-performance-development` | Battery, CPU/GPU tuning, and thermal management. |
| `personalization-development` | Themes, fonts, icons, and animations. |

### Installation

Place this directory in your DeepSeek Harness skills path (e.g., `~/.dsh/skills/` or configured workspace):

```bash
git clone https://github.com/YOUR_USERNAME/ubuntu-modification-skills.git ~/.dsh/skills/ubuntu-modification-skills
```

The agent will automatically discover the skills via their YAML frontmatter.

### Usage

Invoke the router skill for any Ubuntu modification task:

> "Use ubuntu-system-development to plan a change for GNOME Shell extensions."

The agent will:
1. Detect your Ubuntu version and components.
2. Verify compatibility against official docs.
3. Propose a safe implementation level.
4. Generate a detailed plan (default mode).

### License

MIT License — see [LICENSE](LICENSE).

---

## Русский

**Ubuntu Modification Skills** — это модульный набор навыков (skills) для агентов DeepSeek Harness, предназначенный для разработки, сборки, тестирования, применения и сопровождения модификаций **только для Ubuntu**.

Этот репозиторий содержит определения самих навыков (файлы `SKILL.md`, справочные материалы и шаблоны). Он не изменяет установленную систему Ubuntu напрямую, а инструктирует ИИ-агента о том, как безопасно планировать и выполнять такие изменения.

### Возможности

- **Модульная архитектура**: Центральный маршрутизатор (`ubuntu-system-development`) загружает только те навыки, которые необходимы для конкретной задачи, экономя контекст.
- **Безопасность прежде всего**: По умолчанию используется режим `plan` (анализ без изменений). Режимы `assisted` и `autonomous` включаются только по явному запросу пользователя.
- **Проверка версий**: Обязательная проверка точной версии Ubuntu и компонентов (GNOME, Mutter, GTK, Wayland и др.) по официальным источникам перед началом работы. Остановка при неизвестной совместимости.
- **Пассивный реестр**: Описание JSON-реестра в `/var/lib/ubuntu-modifications/registry/` для учёта применённых изменений без автоматического исправления или удаления.
- **Интеграция с GNOME Settings**: Руководство по созданию панелей только для чтения в настройках GNOME для просмотра статуса модификаций.
- **Поддержка обновлений**: Стратегии сохранения патчей и конфигураций при обновлениях Ubuntu.

### Состав набора

| Навык | Описание |
| :--- | :--- |
| `ubuntu-system-development` | Главный маршрутизатор для анализа, проверок и распределения задач. |
| `ubuntu-compatibility` | Проверка версий и сверка с официальными источниками. |
| `ubuntu-source-development` | Получение исходников, рабочие копии и управление сериями патчей. |
| `ubuntu-build-test` | Сборка пакетов `.deb` и тестирование в изолированной среде. |
| `ubuntu-modification-upgrades` | Миграция модификаций при обновлении системы. |
| `ubuntu-system-operations` | Применение изменений с ограниченными правами и резервным копированием. |
| `ubuntu-rollback` | Восстановление состояния после сбоев. |
| `gnome-desktop-development` | GNOME Shell, расширения и поведение рабочего стола. |
| `gnome-settings-development` | Пользовательские панели и интеграция с GSettings. |
| `window-management-development` | Mutter, Wayland и правила размещения окон. |
| `file-manager-development` | Nautilus, GVfs и обработка MIME-типов. |
| `terminal-development` | Профили GNOME Terminal/Ptyxis и интеграция с оболочкой. |
| `network-development` | NetworkManager, netplan и настройки подключения. |
| `processes-services-development` | Юниты systemd и жизненный цикл служб. |
| `power-performance-development` | Батарея, тюнинг CPU/GPU и управление температурами. |
| `personalization-development` | Темы, шрифты, иконки и анимации. |

### Установка

Поместите этот каталог в путь поиска навыков DeepSeek Harness (например, `~/.dsh/skills/` или настроенный рабочий каталог):

```bash
git clone https://github.com/YOUR_USERNAME/ubuntu-modification-skills.git ~/.dsh/skills/ubuntu-modification-skills
```

Агент автоматически обнаружит навыки благодаря их YAML-frontmatter.

### Использование

Вызывайте навык-маршрутизатор для любой задачи по модификации Ubuntu:

> «Используй ubuntu-system-development, чтобы спланировать изменение расширений GNOME Shell.»

Агент выполнит следующие шаги:
1. Определит вашу версию Ubuntu и компоненты.
2. Проверит совместимость по официальным документам.
3. Предложит наименее рискованный уровень реализации.
4. Создаст детальный план (режим по умолчанию).

### Лицензия

MIT License — см. [LICENSE](LICENSE).
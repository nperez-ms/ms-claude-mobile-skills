# ms-claude-mobile-skills

Custom Claude Code skills for Macro Securities mobile projects (React Native / Expo).

## Setup

Add this repository as a skill source in the ms-app project:

```bash
# From the ms-app project directory
claude mcp add-skill /path/to/ms-claude-mobile-skills/skills
```

Or configure in `.claude/settings.json`:

```json
{
  "skills": [
    "/path/to/ms-claude-mobile-skills/skills"
  ]
}
```

## Skills

| Skill | Command | Description |
|-------|---------|-------------|
| [start-app](skills/start-app/SKILL.md) | `/start-app` | Starts the local Expo development environment. Checks dependencies, clears cache if needed, and launches the dev server. |
| [build-app](skills/build-app/SKILL.md) | `/build-app <platform> <profile>` | Runs EAS Build for iOS/Android on dev or prod with auto-submit to stores. |
| [ota-update](skills/ota-update/SKILL.md) | `/ota-update <channel> [canary]` | Publishes OTA updates via EAS Update. Supports full updates and canary (progressive rollout at 15%). |
| [new-screen](skills/new-screen/SKILL.md) | `/new-screen <name> [tab]` | Creates a new screen following project conventions: file in `app/`, `Routes` enum, `NavigationParams`, and screen component in the module. |
| [new-module](skills/new-module/SKILL.md) | `/new-module <name>` | Scaffolds a feature module with the standard structure: `components/`, `hooks/`, `types/`, barrel exports. |
| [cmg](skills/cmg/SKILL.md) | `/cmg <ticket>` | Generates commit messages with corporate format `[AMS-TICKET]: Title + description`. Auto-detects ticket from branch name. |

## Project conventions

These skills are designed to follow **ms-app** conventions:

- **Expo Router** with file-based routing
- **Feature modules** in `modules/` with barrel exports
- **Thin screens** in `app/` that delegate to module components
- **React Query** for data fetching with centralized query keys
- **Zustand** for persistent client state
- **Design tokens** from `@macrosecurities/ms-toolkit`
- **Path aliases** with `@/` (e.g., `@/components/ui`, `@/modules/portfolio`)
- **EAS Build + EAS Update** for CI/CD and OTA updates

## Structure

```
ms-claude-mobile-skills/
├── README.md
└── skills/
    ├── start-app/
    │   └── SKILL.md
    ├── build-app/
    │   └── SKILL.md
    ├── ota-update/
    │   └── SKILL.md
    ├── new-screen/
    │   └── SKILL.md
    ├── new-module/
    │   └── SKILL.md
    └── cmg/
        └── SKILL.md
```

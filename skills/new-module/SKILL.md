---
name: new-module
description: >
  Scaffolds a new feature module in ms-app with the standard folder structure.
  Use when the user says: "create module", "new module", "new feature",
  "create feature", "scaffold module".
  Generates the full structure: components, hooks, types, index.ts with barrel exports.
allowed-tools: Bash(mkdir *), Read, Write, Edit, Glob
---

# New Module - Create a new feature module

Creates a new module in `modules/` following ms-app project conventions.

## Expected argument

`$ARGUMENTS`

Format: `/new-module <name> [--with screens,services,schemas,constants]`

- **name**: module name in kebab-case (e.g., `notifications`, `order-book`)
- **--with** (optional): additional folders to include. Default folders created: `components`, `hooks`, `types`

If no arguments were provided, ask:
1. Module name?
2. Does it need additional folders? (screens, services, schemas, constants)

## Structure to generate

### Base structure (always created)

```
modules/<name>/
├── index.ts
├── components/
│   └── index.ts
├── hooks/
│   └── index.ts
└── types/
    └── index.ts
```

### With additional options

```
modules/<name>/
├── index.ts              # Main barrel export
├── components/
│   └── index.ts
├── hooks/
│   └── index.ts
├── types/
│   └── index.ts
├── screens/              # (if --with screens)
│   └── index.ts
├── services/             # (if --with services)
│   └── index.ts
├── schemas/              # (if --with schemas)
│   └── index.ts
└── constants/            # (if --with constants)
    └── index.ts
```

## Files to generate

### `modules/<name>/index.ts` (main barrel)

```typescript
export * from './components';
export * from './hooks';
export * from './types';
```

If additional folders were included, add the corresponding exports:

```typescript
export * from './components';
export * from './hooks';
export * from './types';
export * from './screens';   // if --with screens
export * from './services';  // if --with services
export * from './schemas';   // if --with schemas
export * from './constants'; // if --with constants
```

### Each subfolder `index.ts`

Create with a placeholder comment:

```typescript
// Export <name> <subfolder> here
```

### If `services/` is included, create a base query keys file

`modules/<name>/services/index.ts`:

```typescript
// Export <name> services here
```

### If `types/` is included, create the base types file

`modules/<name>/types/index.ts`:

```typescript
// Export <name> types here
```

## Post-creation

Inform the user:
- Structure created at `modules/<name>/`
- How to import from the module: `import { ... } from '@/modules/<name>';`
- Reminder that `@/modules/` path aliases work automatically
- Suggest next steps:
  1. Add types in `types/index.ts`
  2. Create data fetching hooks in `hooks/`
  3. Create components in `components/`
  4. If a screen is needed: use `/new-screen`

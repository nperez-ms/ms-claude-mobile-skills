---
name: new-screen
description: >
  Creates a new screen in ms-app following project conventions.
  Use when the user says: "create screen", "new screen", "add route",
  "new page", "add screen".
  Generates the file in app/, updates the Routes enum and NavigationParams.
allowed-tools: Bash(git *), Read, Write, Edit, Glob
---

# New Screen - Create a new screen

Scaffolds a new screen in ms-app following Expo Router and project conventions.

## Expected argument

`$ARGUMENTS`

Format: `/new-screen <name> [tab] [--params key:type,key:type]`

- **name**: screen name in kebab-case (e.g., `order-detail`)
- **tab** (optional): parent tab where the screen should live (home, portfolio, market, activity, profile). If omitted, creates a root route.
- **--params** (optional): typed navigation parameters (e.g., `--params orderId:string,symbol:string`)

If no arguments were provided, ask:
1. Screen name?
2. Inside which tab? (home / portfolio / market / activity / profile / root)
3. Does it receive navigation parameters? If so, which ones?

## Process

### 1. Create the screen file

**Inside a tab** (`app/(tabs)/<tab>/<name>.tsx`):

```tsx
import { <PascalName>Screen } from '@/modules/<tab>';

export default function <PascalName>ScreenRoute() {
  return <<PascalName>Screen />;
}
```

**Root route** (`app/<name>.tsx`):

```tsx
import { <PascalName>Screen } from '@/modules/<name>';

export default function <PascalName>ScreenRoute() {
  return <<PascalName>Screen />;
}
```

> **Convention**: Screens in `app/` are thin wrappers that only import and render a component from the corresponding module.

### 2. Update the Routes enum

In `types/navigation.ts`, add the new route to the `Routes` enum:

**Inside a tab:**
```typescript
// In the Routes enum, add:
<UPPER_SNAKE_NAME> = '/(tabs)/<tab>/<name>',
```

**Root route:**
```typescript
// In the Routes enum, add:
<UPPER_SNAKE_NAME> = '/<name>',
```

### 3. Update NavigationParams

In `types/navigation.ts`, add the entry to `NavigationParams`:

**Without parameters:**
```typescript
[Routes.<UPPER_SNAKE_NAME>]: undefined;
```

**With parameters:**
```typescript
[Routes.<UPPER_SNAKE_NAME>]: {
  <key1>: <type1>;
  <key2>: <type2>;
};
```

### 4. Create the screen component in the module

Check if the module exists in `modules/<tab>/` or `modules/<name>/`.

**If the module already exists**, create the screen component:

`modules/<module>/screens/<PascalName>Screen.tsx`:
```tsx
import { View, StyleSheet } from 'react-native';
import { Header } from '@/components/layout';
import { View as ThemedView } from '@/components/Themed';
import { Text } from '@/components/ui';
import { colors } from '@/constants/designTokens';

export const <PascalName>Screen = () => {
  return (
    <ThemedView style={[styles.container, { backgroundColor: colors.theme.background }]}>
      <Header variant="back-title" />
      <View style={styles.content}>
        <Text>TODO: <PascalName></Text>
      </View>
    </ThemedView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  content: {
    flex: 1,
    padding: 16,
  },
});
```

If the module has a `screens/index.ts`, add the export. If the `screens/` folder doesn't exist, create it with its `index.ts`.

**If the module does NOT exist**, inform the user that they should first create the module with `/new-module` or specify which existing module should contain the component.

### 5. Update barrel exports

Ensure the screen is properly re-exported through the module's barrel files (`index.ts`).

### 6. Verify the tab's _layout.tsx

If the screen goes inside a tab, verify that the tab's `_layout.tsx` uses `Stack` and no special configuration is needed. If the screen requires a custom header or special animation, mention it to the user.

## Summary on completion

Show the user:
- Files created/modified
- Navigation route: `Routes.<UPPER_SNAKE_NAME>`
- How to navigate: `navigate(Routes.<UPPER_SNAKE_NAME>, { params: { ... } })`
- Reminder: the screen component has TODO content for them to fill in

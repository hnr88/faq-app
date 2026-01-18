# i18n-sync

**Type:** Frontend Agent
**Location:** `.claude/agents/i18n-sync.md`
**Model:** Sonnet

## Overview

The i18n-sync agent ensures all translation files are synchronized across all locales. It prevents missing translation keys that could cause UI errors or placeholder text in production.

## Purpose

- Identify changes to translation keys
- Locate all locale files
- Add placeholders for missing translations
- Report inconsistencies across locales
- Maintain consistent key structure

## When to Use

Trigger this agent after:
- Adding new translation keys to any locale file
- Modifying existing translations
- Creating components with `useTranslations` or `getTranslations`
- Any edit to translation JSON files

## How It Works

### 1. Detect Changes

The agent monitors for changes to:
- `src/i18n/messages/en.json` (source of truth)
- Other locale files (hu.json, fr.json, etc.)

### 2. Analyze All Locales

Scans all locale files in `src/i18n/messages/`:
- Identifies keys present in one locale but missing in others
- Detects extra keys in non-English locales
- Validates JSON syntax

### 3. Add Placeholders

For missing translation keys, adds placeholders with format:
```json
{
  "newKey": "[TODO: hu] English original text"
}
```

Where "hu" is the locale code for the missing translation.

### 4. Report Changes

Generates report showing:
- Keys added to each locale
- Keys removed from each locale
- Validation errors (JSON syntax, etc.)
- Action items for human translators

## Translation File Structure

```
src/i18n/messages/
├── en.json          # English (source of truth)
├── hu.json          # Hungarian
├── fr.json          # French (example)
└── de.json          # German (example)
```

## Key Naming Conventions

### Namespaces

Group related translations using dot notation:
```json
{
  "Home": {
    "title": "Welcome",
    "subtitle": "Get started"
  },
  "Common": {
    "save": "Save",
    "cancel": "Cancel",
    "delete": "Delete"
  }
}
```

### Format

- Use camelCase for keys: `userName`, `saveButton`
- Use PascalCase for namespaces: `Home`, `Common`, `UserProfile`
- Be descriptive but concise: `saveChanges` not `saveButtonThatSavesChanges`

## Using Translations in Components

### useTranslations Hook (Client Components)

```jsx
'use client';
import { useTranslations } from 'next-intl';

export function WelcomeMessage() {
  const t = useTranslations('Home');
  return (
    <div>
      <h1>{t('title')}</h1>
      <p>{t('subtitle')}</p>
    </div>
  );
}
```

### getTranslations (Server Components)

```jsx
import { getTranslations } from 'next-intl/server';

export default async function Page() {
  const t = await getTranslations('Home');
  return (
    <div>
      <h1>{t('title')}</h1>
      <p>{t('subtitle')}</p>
    </div>
  );
}
```

## Critical Rules

1. **Never delete translations without confirmation** - Might be used elsewhere
2. **Always add placeholders for missing keys** - Prevents runtime errors
3. **Preserve identical key structure** - Keys must match across all locales
4. **Validate JSON after modifications** - Syntax errors break i18n
5. **English is source of truth** - All other locales follow en.json structure

## Workflow

### Adding New Translation

1. Add key to `src/i18n/messages/en.json`
2. Run i18n-sync agent (or it triggers automatically)
3. Agent adds `[TODO: locale]` placeholders to other locale files
4. Translate placeholders for target locales
5. Remove `[TODO: locale]` prefix when translated

### Removing Translation

1. Remove key from `src/i18n/messages/en.json`
2. Run i18n-sync agent
3. Agent confirms removal across all locales
4. Review and confirm no usages in code

### Modifying Translation

1. Update key in `src/i18n/messages/en.json`
2. Run i18n-sync agent
3. Agent reports which locales need updating
4. Update translations in affected locales

## Best Practices

1. **Add keys to en.json first** - This is the source of truth
2. **Use namespaces** - Group related translations (`Home`, `Common`, `UserProfile`)
3. **Run i18n-sync after adding keys** - Don't leave locales out of sync
4. **Review TODO placeholders** - Get translations before launch
5. **Use consistent key names** - Follow naming conventions
6. **Test all locales** - Verify translations display correctly
7. **Keep translations short** - Long text may need UI redesign

## Example Translation Files

### en.json (Source)
```json
{
  "Home": {
    "title": "Welcome to faq-app",
    "subtitle": "Your FAQ companion",
    "getStarted": "Get Started"
  },
  "Common": {
    "save": "Save",
    "cancel": "Cancel"
  }
}
```

### hu.json (Synced)
```json
{
  "Home": {
    "title": "[TODO: hu] Welcome to faq-app",
    "subtitle": "[TODO: hu] Your FAQ companion",
    "getStarted": "[TODO: hu] Get Started"
  },
  "Common": {
    "save": "[TODO: hu] Save",
    "cancel": "[TODO: hu] Cancel"
  }
}
```

## Common Issues

### Missing Translation Keys
- **Symptom**: `[missing key: Home.title]` displays in UI
- **Cause**: Key exists in en.json but not in other locales
- **Fix**: Run i18n-sync to add placeholders, then translate

### JSON Syntax Errors
- **Symptom**: App fails to load, i18n errors in console
- **Cause**: Trailing commas, unclosed braces in JSON files
- **Fix:** Use JSON linter, validate after changes

### Inconsistent Key Structure
- **Symptom**: Some keys missing in specific locales
- **Cause**: Manual edits without syncing
- **Fix:** Run i18n-sync to reconcile differences

## Internationalization Resources

- [next-intl Documentation](https://next-intl.dev)
- [Internationalization (i18n) Guide](https://nextjs.org/docs/app/building-your-application/routing/internationalization)
- [ISO 639-1 Language Codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)

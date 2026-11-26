# appLocale

> Picks the language for the SDK's own dialogs and the app's strings, and looks up the app's translated text with `{name}` placeholders.

Source: https://skathi.land/app-api/app-locale/

- Kind: Property (Locale)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { appLocale } from "skathi:app";

readonly appLocale.resolved: string
appLocale.language: string | null
readonly appLocale.available: readonly string[]
appLocale.define(messages: Messages): void
appLocale.t(key: string, args?: MessageArgs): string
```

## Behavior

- The SDK's own text (the microphone prompt, the crash dialog) ships in `am`, `cs`, `da`, `de`, `el`, `en`, `es`, `fi`, `fr`, `hi`, `hu`, `id`, `it`, `ja`, `kk`, `ko`, `nb`, `nl`, `pl`, `pt-BR`, `ro`, `ru`, `sv`, `tr`, `uz`, `vi`, `zh-Hans` and `zh-Hant`. An app adds its own catalogs with `define()`, and `sk.*` keys reword or translate the SDK's text.
- The language follows `navigator.languages` unless `language` overrides it. `navigator.language` itself never changes.
- Catalogs and the override live in the host process: they outlast a reload, and are gone at the next launch.
- Not reactive: changing `language` does not re-render anything by itself. Keep the language in a `ref` (Vue) or `$state` (Svelte) and read `t` through it.

## Examples

### A small i18n composable

Templates call `t.value(…)` through the computed, so they re-render when `setLanguage()` runs.

```ts
import { computed, ref } from "vue";
import type { MessageArgs } from "@skathi-native/runtime";
import { appLocale } from "skathi:app";

appLocale.define({
  en: { "inbox.title": "Inbox", "inbox.unread": "{count} unread" },
  de: { "inbox.title": "Posteingang", "inbox.unread": "{count} ungelesen" },
});

const language = ref(appLocale.resolved);

export function useI18n() {
  const setLanguage = (tag: string | null) => {
    appLocale.language = tag;
    language.value = appLocale.resolved;
  };
  const t = computed(() => {
    void language.value;
    return (key: string, args?: MessageArgs) => appLocale.t(key, args);
  });
  return { language, setLanguage, t };
}
```

## Related

- [appLocale.define()](locale-define.md)
- [appLocale.t()](locale-t.md)
- [appLocale.language](locale-language.md)
- [appLocale.resolved / available](locale-resolved.md)

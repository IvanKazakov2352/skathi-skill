# appLocale.language

> The language the user chose in the app, overriding `navigator.languages`; `null` follows the system.

Source: https://skathi.land/app-api/locale-language/

- Kind: Property (Locale)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appLocale.language: string | null
```

## Behavior

- Setting it changes `resolved`, the text of `t`, and the language of the SDK's dialogs from then on.
- `null`, `undefined` or an empty string go back to following the system. A tag is stored in canonical form.
- It is not saved across launches: keep the choice in `localStorage` and set it again at startup.
- Not reactive: changing `language` does not re-render anything by itself. Keep the language in a `ref` (Vue) or `$state` (Svelte) and read `t` through it.

## Examples

### A language menu in Svelte

```svelte
<script lang="ts">
  import { appLocale } from "skathi:app";

  appLocale.language = localStorage.getItem("language");
  let current = $state(appLocale.resolved);

  function choose(tag: string | null) {
    appLocale.language = tag;
    if (tag) localStorage.setItem("language", tag);
    else localStorage.removeItem("language");
    current = appLocale.resolved;
  }
</script>

<select value={appLocale.language ?? ""} onchange={(e) => choose(e.currentTarget.value || null)}>
  <option value="">System ({current})</option>
  <option value="en">English</option>
  <option value="de">Deutsch</option>
</select>
```

## Edge cases

- A value that is not a language tag throws a `RangeError` and keeps the previous setting.

## Related

- [appLocale.resolved / available](locale-resolved.md)
- [appLocale](app-locale.md)

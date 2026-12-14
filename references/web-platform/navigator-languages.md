# navigator.languages

> The user's preferred languages, most preferred first.

Source: https://skathi.land/web-platform/navigator-languages/

- Kind: Property (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/languages

## Syntax

```ts
readonly navigator.languages: readonly string[]
```

## Behavior

- The system's language preferences.

## Examples

### Pick the best of your app's translations

```ts
const available = ["en", "de", "ru", "pt-BR"];

function pickLocale(): string {
  for (const tag of navigator.languages) {
    if (available.includes(tag)) return tag;
    const base = tag.split("-")[0];
    if (available.includes(base)) return base;
  }
  return "en";
}
```

## Edge cases

- The array is frozen and is the same object on every read.
- System spellings become BCP 47 tags: `pt_BR.UTF-8@euro` reads as `pt-BR`, and `C` or `POSIX` is skipped. Duplicates are dropped.

## Related

- [navigator.language](navigator-language.md)
- [Accept-Language](accept-language.md)

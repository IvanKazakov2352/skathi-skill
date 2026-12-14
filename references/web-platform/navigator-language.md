# navigator.language

> The user's preferred language.

Source: https://skathi.land/web-platform/navigator-language/

- Kind: Property (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/language

## Syntax

```ts
readonly navigator.language: string
```

## Behavior

- The system's language preferences.

## Examples

### Format prices in the user's language

```ts
const price = new Intl.NumberFormat(navigator.language, {
  style: "currency",
  currency: "EUR",
});
totalLabel.value = price.format(order.total);
```

## Edge cases

- `navigator.language` is `navigator.languages[0]`, or `"en-US"` when the system reports none.
- It is read from the system once, when the app starts: a change in the system settings shows after a restart, and no `languagechange` event fires.
- `appLocale.language` does not change it. That override applies to the SDK's own dialogs and to `appLocale.t`.

## Related

- [navigator.languages](navigator-languages.md)
- [Accept-Language](accept-language.md)

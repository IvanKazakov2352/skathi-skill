# Accept-Language

> The request header that lists the languages the user prefers.

Source: https://skathi.land/web-platform/accept-language/

- Kind: Feature (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/HTTP/Reference/Headers/Accept-Language

## Behavior

- Set from `navigator.languages`, weighted as Chrome does.

## Examples

### Ask for one response in a specific language

A header you set replaces the default for that request.

```ts
const res = await fetch("https://api.example.com/v1/help", {
  headers: { "Accept-Language": "de-DE,de;q=0.9" },
});
helpText.value = await res.text();
```

## Edge cases

- `navigator.languages` of `ru-RU, en-US` is sent as `ru-RU,ru;q=0.9,en-US;q=0.8,en;q=0.7`: base languages are added after their regional tags, and each weight drops by 0.1, down to 0.1.
- WebSocket handshakes send it too.
- The system languages are read once, when the app starts.

## Related

- [navigator.languages](navigator-languages.md)
- [fetch](fetch.md)

# navigator.canShare

> Reports whether some data can be shared with `navigator.share`.

Source: https://skathi.land/web-platform/navigator-can-share/

- Kind: Method (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/canShare

## Behavior

- The system share sheet; text, URLs and files.

## Examples

### Offer sharing only for data the system can take

```ts
const data = { files: [invoicePdf], title: "Invoice 2026-11" };
if (navigator.canShare(data)) {
  await navigator.share(data);
} else {
  saveCopy(invoicePdf);
}
```

## Edge cases

- It returns `false` for `{}`, for no argument, for `{ files: [] }`, for an invalid `url`, and for a `files` entry that is not a `File`.
- It does not check for a user activation, so `true` does not mean `share()` will open.

## Related

- [navigator.share](navigator-share.md)

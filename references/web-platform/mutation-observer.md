# MutationObserver

> Reports changes to the DOM tree.

Source: https://skathi.land/web-platform/mutation-observer/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/MutationObserver

## Behavior

- `childList` and `attributes` are observed.

## Examples

### Follow a log view as lines are added

```ts
export function followLog(log: HTMLElement) {
  const observer = new MutationObserver(() => {
    requestAnimationFrame(() => (log.scrollTop = log.scrollHeight));
  });
  observer.observe(log, { childList: true });
  return () => observer.disconnect();
}
```

### React when a theme class changes on the root

```ts
export function onThemeChange(apply: (dark: boolean) => void) {
  const root = document.documentElement;
  new MutationObserver(() => apply(root.classList.contains("dark"))).observe(root, {
    attributes: true,
    attributeFilter: ["class"],
  });
}
```

## Edge cases

- `observe(document, ...)` observes the root element.
- Observing something that is not a rendered element observes nothing and logs an advisory.
- `attributeFilter` alone turns on `attributes`.
- `previousSibling` and `nextSibling` on records are always `null`.

## Limitations

- `characterData` is not observed.

## Related

- [ResizeObserver](resize-observer.md)
- [IntersectionObserver](intersection-observer.md)

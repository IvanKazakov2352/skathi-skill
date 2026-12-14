# <SkWindow @move>

> Reports the new client rectangle when a visible pop-out changes screen position.

Source: https://skathi.land/window-api/sk-window-event-move/

- Kind: Event (Pop-out windows)
- Status in Skathi: Partial since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @move="saveBounds" />
```

## Behavior

- The callback receives a SkWindowRect in the same CSS px as bounds. Use onmove in Svelte. Wayland keeps window positions private.

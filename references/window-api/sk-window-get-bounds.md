# <SkWindow> getBounds()

> Reads the last native client rectangle in the coordinates accepted by the bounds prop.

Source: https://skathi.land/window-api/sk-window-get-bounds/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Partial since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
getBounds(): SkWindowRect | null
```

## Behavior

- Returns null before opening, after closing, and on Wayland where global placement is unavailable.

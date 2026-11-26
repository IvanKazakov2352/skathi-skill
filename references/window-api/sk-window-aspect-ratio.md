# <SkWindow aspectRatio>

> Locks the pop-out’s client aspect ratio during resize.

Source: https://skathi.land/window-api/sk-window-aspect-ratio/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :aspect-ratio="16 / 9" />
```

## Behavior

- Live. Omitting the prop restores the window’s default.

# <SkWindow maxHeight>

> Limits the pop-out’s client height in CSS pixels.

Source: https://skathi.land/window-api/sk-window-max-height/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :max-height="360" />
```

## Behavior

- Live. Omitting the prop restores the window’s default.

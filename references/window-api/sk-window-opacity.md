# <SkWindow opacity>

> Applies native window alpha between 0 and 1.

Source: https://skathi.land/window-api/sk-window-opacity/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :opacity="0.8" />
```

## Behavior

- Live. Omitting the prop restores the window’s default.

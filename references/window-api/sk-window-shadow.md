# <SkWindow shadow>

> Shows or hides the native drop shadow on macOS.

Source: https://skathi.land/window-api/sk-window-shadow/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.11.0
- Platforms: Windows: not planned, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :shadow="false" />
```

## Behavior

- Live. The default is true. Windows and Linux use the compositor's window shadow.

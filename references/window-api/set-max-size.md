# appWindow.setMaxSize()

> Sets the maximum client size in CSS pixels while the main window is open.

Source: https://skathi.land/window-api/set-max-size/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setMaxSize({ width, height } | null): void
```

## Behavior

- A smaller maximum shrinks a windowed client. Pass null to clear it. The minimum takes priority when two limits conflict.

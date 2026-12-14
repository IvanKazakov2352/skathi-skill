# <SkWindow> focus()

> Asks the OS to activate an already visible, focusable pop-out.

Source: https://skathi.land/window-api/sk-window-focus/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Partial since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
focus(): void
```

## Behavior

- The compositor may decline activation. The pop-out keeps its current visibility.

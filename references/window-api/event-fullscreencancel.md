# fullscreencancel (appWindow)

> Reports a native fullscreen transition cancelled by AppKit.

Source: https://skathi.land/window-api/event-fullscreencancel/

- Kind: Event (Window events)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: not planned, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("fullscreencancel", handler)
```

## Behavior

- event.detail.fullscreen is the requested destination. The existing windowed or fullscreen state remains in effect.

# fullscreenwillchange (appWindow)

> Reports the direction of a fullscreen transition before its completion.

Source: https://skathi.land/window-api/event-fullscreenwillchange/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("fullscreenwillchange", handler)
```

## Behavior

- Read event.detail.fullscreen for the destination. On macOS the source is AppKit’s will-enter or will-exit notification, including transitions initiated by the green button. On Windows and Linux the host publishes it before fullscreenchange in the same state update.

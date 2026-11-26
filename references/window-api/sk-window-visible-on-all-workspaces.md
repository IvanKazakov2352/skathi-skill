# <SkWindow visibleOnAllWorkspaces>

> Lets a floating mini player join fullscreen Spaces on macOS. X11 requests all desktops.

Source: https://skathi.land/window-api/sk-window-visible-on-all-workspaces/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: not planned, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow always-on-top visible-on-all-workspaces />
```

## Behavior

- Live. Omitting the prop restores the window’s default.

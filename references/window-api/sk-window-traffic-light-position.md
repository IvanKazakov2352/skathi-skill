# <SkWindow trafficLightPosition>

> Overrides the close button’s title-bar position on macOS.

Source: https://skathi.land/window-api/sk-window-traffic-light-position/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: not planned, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :traffic-light-position="{ x: 14, y: 8 }" />
```

## Behavior

- Live. Omitting the prop restores the window’s default.

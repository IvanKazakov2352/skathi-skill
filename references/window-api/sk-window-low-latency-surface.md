# <SkWindow lowLatencySurface>

> Enables on-demand Metal presentation for this macOS pop-out.

Source: https://skathi.land/window-api/sk-window-low-latency-surface/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: not planned, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :low-latency-surface="true" />
```

## Behavior

- Defaults to false. Set the prop when opening the window. Other windows keep their own frame pacing.

## Related

- [window.lowLatencySurface](config-window-low-latency-surface.md)

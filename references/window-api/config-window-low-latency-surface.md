# window.lowLatencySurface

> Lets a macOS player window present frames on demand.

Source: https://skathi.land/window-api/config-window-low-latency-surface/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: not planned, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "lowLatencySurface": true } }
```

## Behavior

- It is read once when the window opens; a change needs a restart.
- Defaults to false. Isolated surface frames wake the window immediately after a pause. The display link paces continuous playback and UI animation. Display sync stays enabled.

## Related

- [<SkWindow lowLatencySurface>](sk-window-low-latency-surface.md)

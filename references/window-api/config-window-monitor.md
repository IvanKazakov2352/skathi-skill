# window.monitor

> Picks the monitor the main window opens on.

Source: https://skathi.land/window-api/config-window-monitor/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "monitor": "primary" | "cursor" | number } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `monitor` (optional) | `"primary" \| "cursor" \| number` | `"primary"`: the primary monitor. `"cursor"`: the monitor under the mouse pointer. A number: the monitor at that index, from `0`, in the OS's own order. Default: ``"primary"``. |

## Behavior

- It is read once when the window opens; a change needs a restart.
- `x` and `y` are measured from this monitor's work area; without them the window is centred on it.
- An index past the last monitor opens the window on the primary monitor and prints an advisory.
- The indices are in the same order as `<SkWindow :monitor>`.

## Examples

### Open where the user is looking

```ts
{
  "window": { "monitor": "cursor" }
}
```

### Open on the second monitor, at its top-right

```ts
{
  "window": { "monitor": 1, "x": 100000, "y": 0 }
}
```

## Limitations

- On macOS and Linux, `"cursor"` opens on the primary monitor with an advisory.
- On Linux under Wayland, the compositor picks the monitor.

## Related

- [window.x](config-window-x.md)
- [window.center](config-window-center.md)
- [<SkWindow monitor>](sk-window-monitor.md)

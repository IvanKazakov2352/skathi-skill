# window.hdrOutput

> Starts the main window asking for an HDR target.

Source: https://skathi.land/window-api/config-window-hdr-output/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.12.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- New in 0.12: Arrived in 0.12.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "hdrOutput": boolean } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `hdrOutput` (optional) | `boolean` | Whether the window draws HDR on a display in HDR mode, whatever the page shows. Default: ``false``. |

## Behavior

- Change it at run time with `appWindow.hdrOutput`. An embedder asks with `Handle::request_hdr_output`.
- Leave it off unless the app shows HDR content outside `<sk-surface>`: a window with a half-float surface switches by itself, and an HDR window takes about three times the memory of an 8-bit one.

## Limitations

- On Linux the window stays 8-bit.

## Related

- [appWindow.hdrOutput](hdr-output.md)

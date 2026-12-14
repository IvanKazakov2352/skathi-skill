# navigator.connection

> Reports the type of the network connection and fires `change` when it changes.

Source: https://skathi.land/web-platform/navigator-connection/

- Kind: Property (Networking)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/connection

## Syntax

```ts
readonly navigator.connection: NetworkInformation
```

## Behavior

- `type` is `"ethernet"`, `"wifi"`, `"cellular"`, `"other"`, `"none"` or `"unknown"`: the same value as `network.type` in [skathi:network](../std/network.md), read from the same system state.
- `change` fires when `type` changes. `onchange` works as well as `addEventListener`.

## Limitations

- `effectiveType`, `downlink`, `downlinkMax` and `rtt` are absent: they need measurements of the connection, which Skathi does not make.
- `saveData` is absent: it is the user's choice to save data, which is not what the connection's cost says. For a connection billed by use, read `metered` from [skathi:network](../std/network.md).

## Types

### ConnectionType

```ts
type ConnectionType = "ethernet" | "wifi" | "cellular" | "other" | "none" | "unknown";
```

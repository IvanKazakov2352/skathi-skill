# ConnectionType

> The values of `network.type`: the physical connection traffic takes.

Source: https://skathi.land/std/connection-type/

- Kind: Type (skathi:network)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { type ConnectionType } from "skathi:network";

export type ConnectionType = "ethernet" | "wifi" | "cellular" | "other" | "none" | "unknown";
```

## Behavior

- On Windows it is the type of the connected adapter with a default gateway. With several, the one with the lowest route metric wins.
- Behind a VPN it is the adapter under the tunnel, and `"other"` only when there is nothing but virtual adapters.
- On macOS it is the interface of the system's current network path. On Linux it is the interface of the default route with the lowest metric.
- On Windows the first read after a change asks the OS, which takes milliseconds. Later reads return the stored value.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `ethernet` | Supported | 0.7.0 |  |
| `wifi` | Supported | 0.7.0 |  |
| `cellular` | Supported | 0.7.0 |  |
| `other` | Supported | 0.7.0 | Another kind of adapter, or nothing but virtual adapters. |
| `none` | Supported | 0.7.0 | No connected adapter has a default gateway. |
| `unknown` | Supported | 0.7.0 | The OS cannot tell. |

## Examples

### Hold large downloads on cellular

```ts
import { network } from "skathi:network";

export function canDownloadNow(bytes: number): boolean {
  if (network.type === "cellular" || network.metered === true) return bytes < 5_000_000;
  return network.online;
}
```

## Related

- [network](network.md)
- [Internet](internet.md)

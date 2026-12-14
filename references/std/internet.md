# Internet

> The values of `network.internet`: the result of the operating system's own connectivity check.

Source: https://skathi.land/std/internet/

- Kind: Type (skathi:network)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { type Internet } from "skathi:network";

export type Internet = "full" | "limited" | "portal" | "none" | "unknown";
```

## Behavior

- On Windows the value comes from the system's connectivity check, on Linux from NetworkManager's.
- Skathi sends no probe of its own. An app that needs its server checks its server.
- `"limited"` and `"portal"` are both online: `network.online` is `true` for them.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `full` | Supported | 0.7.0 | The OS reached the internet. |
| `limited` | Supported | 0.7.0 | A network without internet. |
| `portal` | Supported | 0.7.0 | A captive portal: the network asks for a sign-in first. |
| `none` | Supported | 0.7.0 | No network. |
| `unknown` | Supported | 0.7.0 | The OS cannot tell. |

## Examples

### Explain why a request may fail

```ts
import { network, type Internet } from "skathi:network";

const hints: Record<Internet, string | null> = {
  full: null,
  unknown: null,
  limited: "This network has no internet access.",
  portal: "Sign in to this network in a browser first.",
  none: "There is no network connection.",
};

export function connectionHint(): string | null {
  return hints[network.internet];
}
```

## Limitations

- On macOS the value is `"none"` without a network and `"unknown"` with one: the system has no connectivity check to ask.
- On Linux without NetworkManager the value is `"unknown"`.
- On Windows before Windows 10 2004 the value is `"unknown"`.

## Related

- [network](network.md)
- [ConnectionType](connection-type.md)

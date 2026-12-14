# SocketError

> What a socket call rejects with: an `Error` with the web's `name`, Node's `code` and the system's `osError`.

Source: https://skathi.land/std/socket-error/

- Kind: Type (skathi:network)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { type SocketError } from "skathi:network";

export interface SocketError extends Error {
    readonly code: string;
    readonly osError?: number;
}
```

## Behavior

- A call rejects with an `Error` whose `name` is the web's, `code` Node's, and `osError` the system's own number when there is one: `"EFORBIDDEN"` (`NotAllowedError`: no rule covers the destination), `"EACCES"` (`NotAllowedError`: the system refused, as a firewall can), `"ENOTFOUND"` and `"EAI_AGAIN"` (the name could not be resolved; the second is worth a retry), `"ECONNREFUSED"`, `"ECONNRESET"`, `"EPIPE"`, `"EHOSTUNREACH"`, `"ENETUNREACH"`, `"EADDRNOTAVAIL"`, `"EIO"` (all `NetworkError`), `"ETIMEDOUT"` (`TimeoutError`), `"EMFILE"` (`QuotaExceededError`), `"ECANCELED"` (`AbortError`), `"ENOTSUP"` (`NotSupportedError`) and `"EINVAL"` (`TypeError`).

## Related

- [TcpSocket.connect()](tcp-socket-connect.md)
- [TcpSocket](tcp-socket.md)

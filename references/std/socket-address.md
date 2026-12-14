# SocketAddress

> One end of a connection: the numeric address, the port and the family.

Source: https://skathi.land/std/socket-address/

- Kind: Type (skathi:network)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { type SocketAddress } from "skathi:network";

export interface SocketAddress {
    /** The numeric address; IPv6 without brackets. */
    readonly address: string;
    readonly port: number;
    readonly family: "ipv4" | "ipv6";
}
```

## Behavior

- `address` is numeric, an IPv6 address without brackets. `localAddress` is the address the system picked unless `connect()` was given one.

## Related

- [TcpSocket](tcp-socket.md)

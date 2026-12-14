# TlsOptions

> The TLS settings of a connection, and `TlsInfo`, what a TLS connection reports.

Source: https://skathi.land/std/tls-options/

- Kind: Type (skathi:network)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { type TlsOptions, type TlsInfo } from "skathi:network";

export interface TlsOptions {
    /** The name for SNI and the check. Default `host`. */
    serverName?: string;
    /** PEM certificates that replace the system's roots. */
    ca?: string | string[];
    /** SHA-256 of the server's certificate, in hex. */
    fingerprint?: string;
    /** PEM client certificate with its chain. */
    cert?: string;
    /** PEM key of `cert`. */
    key?: string;
    alpn?: string[];
}

export interface TlsInfo {
    readonly alpn: string | null;
    /** DER of the server's certificate, without the chain. */
    readonly peerCertificate: Uint8Array;
}
```

## Behavior

- TLS is not available in this host yet: `tls` in `TcpSocket.connect()` and `startTls()` reject with `ENOTSUP`, and `socket.tls` is `null`.

## Related

- [TcpSocket.connect()](tcp-socket-connect.md)
- [TcpSocket](tcp-socket.md)

# TcpSocket.connect()

> Opens a TCP connection to a host and port sk.config.json allows, with the system's resolver and a race between the name's addresses.

Source: https://skathi.land/std/tcp-socket-connect/

- Kind: Function (skathi:network)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { TcpSocket } from "skathi:network";

TcpSocket.connect(options: TcpConnectOptions): Promise<TcpSocket>

interface TcpConnectOptions {
  host: string                     // a name or an IP address
  port: number                     // 1 to 65535
  noDelay?: boolean                // default true
  keepAlive?: number | false       // seconds of idle time before the first probe, 1 to 32767; default false
  timeout?: number | TimeSpan      // milliseconds for resolving and connecting; default 30000
  localAddress?: string            // the local IP address to connect from
  signal?: AbortSignal
  tls?: boolean | TlsOptions       // not available yet
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.host` | `string` | A name (`"broker.example.com"`) or an IP address (`"192.168.1.50"`, `"fe80::1"` or `"[fe80::1]"`, a link-local one with its `%zone`). A string a strict parser reads as an address is one; anything else must be a name of letters, digits, hyphens and dots, so `"127.1"`, `"0x7f.1"` and `"2130706433"` throw `TypeError` instead of reaching the resolver. Write other scripts in punycode. |
| `options.timeout` | `number \| TimeSpan` | Covers resolving the name and connecting. `0`, or more than 30 days, waits as long as the system does. |

Returns: A [`TcpSocket`](tcp-socket.md) once the connection is made, its `localAddress` and `remoteAddress` filled in.

## Behavior

- A connection opens only if a rule of [`"permissions.network.tcp"`](../sk-config.md#permissions) in sk.config.json covers its host and port. A rule is `host:port`. The host is an IPv4 address, an IPv6 one in brackets (`"[fd00::10]:502"`), a subnet (`"192.168.1.0/24:502"`, `"[fd00::/64]:502"`), a name (`"broker.example.com:8883"`, compared without case and without a final dot), `*.` and a name for every name under it but not the name itself (`"*.plant.local:1883"`), or `*` for any host. The port is a number, a range (`"8000-8099"`) or `*`. A name and an address are different destinations: a rule for a name does not cover the address it resolves to, nor the other way round, as the rules are checked before the name is resolved. A malformed rule is left out and allows nothing; `sk build` and `sk dev` refuse one. The rules are the same under `sk dev`. An app embedded in another program connects where that program allows with `Builder::allow_network(NetworkRule::Tcp(..))`, and the `sockets` feature of the `skathi` crate must be on.
- `"permissions.network"` is not a network sandbox. It limits `TcpSocket` and nothing else: `fetch`, `WebSocket` and native modules reach any host. A name rule trusts DNS, so whoever answers for the name decides the address. Its use is to keep an app's sockets, and every package in it, to the hosts the app was written for.
- A name is resolved by the system's resolver, and every address it gives is tried: the first at once, the next 250 ms later or as soon as one fails, IPv6 and IPv4 in turn, as `fetch` does. The first to connect wins.
- `noDelay` is on unless set to `false`: with Nagle's algorithm a request and its answer can wait up to 40 ms. `keepAlive` sends probes after that many seconds of silence, so a dead peer is noticed on a connection that is otherwise idle.
- `signal` aborts the connection while it is being made; the promise then rejects with `signal.reason`.
- At most 256 sockets are open at once; the next `connect()` rejects with `EMFILE`. On Linux and macOS the host raises the process's soft limit of open files to 8192, or to its hard limit when that is lower, the first time a socket opens.
- A call rejects with an `Error` whose `name` is the web's, `code` Node's, and `osError` the system's own number when there is one: `"EFORBIDDEN"` (`NotAllowedError`: no rule covers the destination), `"EACCES"` (`NotAllowedError`: the system refused, as a firewall can), `"ENOTFOUND"` and `"EAI_AGAIN"` (the name could not be resolved; the second is worth a retry), `"ECONNREFUSED"`, `"ECONNRESET"`, `"EPIPE"`, `"EHOSTUNREACH"`, `"ENETUNREACH"`, `"EADDRNOTAVAIL"`, `"EIO"` (all `NetworkError`), `"ETIMEDOUT"` (`TimeoutError`), `"EMFILE"` (`QuotaExceededError`), `"ECANCELED"` (`AbortError`), `"ENOTSUP"` (`NotSupportedError`) and `"EINVAL"` (`TypeError`).
- `sk check` reports an import of `TcpSocket` in an app with no `"permissions.network"` as the error SK6001, a literal `host` and `port` no rule covers as the warning SK6013, a rule that opens any host as the warning SK6014, and a package in node_modules that imports it as the warning SK6005. Importing only `network` is not reported.

## Examples

### Ask a PLC over Modbus TCP

sk.config.json: "permissions": { "network": { "tcp": ["192.168.1.50:502"] } }

```ts
import { TcpSocket } from "skathi:network";

// Read holding registers 0-9 of unit 1: transaction 1, protocol 0, length 6, unit, function 3, start, count.
const request = Uint8Array.of(0, 1, 0, 0, 0, 6, 1, 3, 0, 0, 0, 10);

await using plc = await TcpSocket.connect({ host: "192.168.1.50", port: 502, timeout: 3000 });
const writer = plc.writable.getWriter();
await writer.write(request);
const { value } = await plc.readable.getReader().read();
```

## Edge cases

- `NotAllowedError` with `code` `"EFORBIDDEN"`: no rule covers the host and port. Nothing is resolved or sent.
- `NetworkError` with `code` `"ENOTFOUND"`: the name is not in DNS. `"EAI_AGAIN"`: the resolver could not answer now, as often right after a device boots; try again later.
- `NetworkError` with `code` `"ECONNREFUSED"`: nothing listens on the port. `"EHOSTUNREACH"`, `"ENETUNREACH"`: no route to the host.
- `TimeoutError` with `code` `"ETIMEDOUT"`: `timeout` passed, or the system gave up.
- `NetworkError` with `code` `"EADDRNOTAVAIL"`: `localAddress` is not an address of this machine, or the host has no address of its family.
- `AbortError` with `code` `"ECANCELED"`: the page reloaded before the connection was made.
- `NotSupportedError` with `code` `"ENOTSUP"`: `tls` was given, or the host was built without the `sockets` feature.
- `TypeError`: `host` is not an address or a host name, or is `0.0.0.0` or `::`, or an option has the wrong type. `RangeError`: `port` is not a whole number from 1 to 65535, `keepAlive` is not from 1 to 32767, or `timeout` is negative.

## Related

- [TcpSocket](tcp-socket.md)
- [SocketAddress](socket-address.md)
- [SocketError](socket-error.md)
- [network](network.md)

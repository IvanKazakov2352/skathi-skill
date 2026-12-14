# TcpSocket

> A TCP connection as a pair of web streams, with half-close, socket options and its two addresses.

Source: https://skathi.land/std/tcp-socket/

- Kind: Class (skathi:network)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { TcpSocket } from "skathi:network";

readonly socket.readable: ReadableStream<Uint8Array>
readonly socket.writable: WritableStream<BufferSource | NativeBuffer | string>
readonly socket.localAddress: SocketAddress
readonly socket.remoteAddress: SocketAddress
readonly socket.tls: TlsInfo | null
readonly socket.closed: Promise<void>
socket.setNoDelay(on: boolean): void
socket.setKeepAlive(seconds: number | false): void
socket.startTls(options?: TlsOptions): Promise<void>
socket.close(): Promise<void>
socket[Symbol.asyncDispose](): Promise<void>
```

## Behavior

- [`TcpSocket.connect()`](tcp-socket-connect.md) makes one; `new TcpSocket()` throws.
- `readable` gives the bytes as they come. The host reads ahead up to 256 KiB per connection, in chunks of up to 64 KiB; past it the host stops reading and TCP holds the sender back. It ends without an error when the peer closes its side. Its `cancel()` stops reading: what comes after is discarded, and writing goes on.
- `writable` takes `BufferSource`, `NativeBuffer` or a string, which goes as UTF-8. A write settles once the system has taken all of its bytes, so the next waits in the stream's queue and a slow peer holds the app back by the usual backpressure.
- `writable.close()` sends what is queued, then FIN: the peer sees the end of the request while `readable` goes on reading its answer; a write after it rejects with `TypeError`, as on any closed stream. `writable.abort()` is `close()`.
- `close()` closes at once: bytes not yet sent are dropped, and a waiting read or write rejects with `ECANCELED`. To send the rest first, close `writable` and wait for it. A second `close()` does nothing.
- `closed` settles once the socket is let go of: after `close()`, or when both sides have closed. A connection reset rejects `closed` and both streams with the same error.
- `setNoDelay()` and `setKeepAlive()` change the options `connect()` set. `tls` is `null`, and `startTls()` rejects with `ENOTSUP`: TLS is not available in this host yet.
- While the window shows, a read or write settles with the next frame, which the host wakes for it; in a hidden or minimised window it settles at once. A protocol of many small requests and answers written in JS is paced by the frame rate there, as a write and its answer each wait for a frame; a tight polling loop belongs in a native module.
- A reload of the page closes every socket the page opened, and a `connect()` that finishes after it closes its socket and rejects with `ECANCELED`. A socket whose object is collected with no read or write waiting is closed then; `await using` closes one at the end of its block.

## Examples

### Send a request, close the sending side, read the whole answer

```ts
import { TcpSocket } from "skathi:network";

await using socket = await TcpSocket.connect({ host: "sensor.plant.local", port: 7000 });
const writer = socket.writable.getWriter();
await writer.write("READ ALL\n");
await writer.close();
const answer = await new Response(socket.readable).text();
```

## Edge cases

- `NetworkError` with `code` `"ECONNRESET"`: the peer reset the connection. `"EPIPE"`: a write after the peer went away.
- `AbortError` with `code` `"ECANCELED"`: a read or write that waited when `close()` was called or the page reloaded.
- `setNoDelay()` and `setKeepAlive()` throw once the socket is closed.

## Related

- [TcpSocket.connect()](tcp-socket-connect.md)
- [SocketAddress](socket-address.md)
- [SocketError](socket-error.md)

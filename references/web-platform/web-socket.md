# WebSocket

> A two-way connection to a server over the WebSocket protocol.

Source: https://skathi.land/web-platform/web-socket/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/WebSocket
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/websocket.rs)

## Syntax

```ts
interface WebSocket extends EventTarget {
    readonly readyState: number;
    readonly bufferedAmount: number;
    readonly protocol: string;
    readonly url: string;
    binaryType: "blob" | "arraybuffer";
    onopen: ((ev: Event) => unknown) | null;
    onerror: ((ev: Event) => unknown) | null;
    onclose: ((ev: CloseEvent) => unknown) | null;
    onmessage: ((ev: MessageEvent<string | Blob | ArrayBuffer>) => unknown) | null;
    send(data: string | ArrayBuffer | ArrayBufferView | Blob): void;
    close(code?: number, reason?: string): void;
    readonly CONNECTING: 0;
    readonly OPEN: 1;
    readonly CLOSING: 2;
    readonly CLOSED: 3;
}
new WebSocket(url: string | URL, protocols?: string | string[]): WebSocket
readonly WebSocket.CONNECTING: 0
readonly WebSocket.OPEN: 1
readonly WebSocket.CLOSING: 2
readonly WebSocket.CLOSED: 3
```

## Additional instance members

| Kind | Members |
| --- | --- |
| Read-only properties | `extensions` |

## Examples

### Keep a chat connection open and reconnect with backoff

The socket never reconnects or pings on its own.

```ts
let delay = 1000;

function connect() {
  const ws = new WebSocket("wss://chat.example.com/live");
  ws.onopen = () => (delay = 1000);
  ws.onmessage = (e) => receive(JSON.parse(e.data));
  ws.onclose = (e) => {
    if (e.code === 1000) return;
    setTimeout(connect, delay);
    delay = Math.min(delay * 2, 30_000);
  };
}
connect();
```

### Drop frames when the socket falls behind

`bufferedAmount` counts the bytes the socket has not yet taken, so it is a real backpressure signal.

```ts
function sendFrame(ws: WebSocket, frame: Uint8Array): boolean {
  if (ws.readyState !== WebSocket.OPEN) return false;
  if (ws.bufferedAmount > 1_000_000) return false;
  ws.send(frame);
  return true;
}
```

## Edge cases

- WebSocket connections go directly to the server in the app and in isolates. They ignore system proxy settings and the `HTTP_PROXY`, `HTTPS_PROXY` and `ALL_PROXY` environment variables.
- `send()` while `CONNECTING` throws `InvalidStateError`. While `CLOSING` or `CLOSED` it sends nothing but still adds to `bufferedAmount`.
- `close(code)` throws `InvalidAccessError` unless the code is 1000 or in 3000–4999, and `SyntaxError` for a reason over 123 UTF-8 bytes.
- `binaryType` defaults to `"blob"`. A message over 64 MiB closes the connection with code 1009.
- At most 64 sockets can be open at once: the next constructor throws `InvalidStateError`.
- The handshake sends no `Origin` header, offers no `permessage-deflate`, and carries the cookie jar's cookies for the URL. Open sockets close on `location.reload()`.

## Types

### CloseEvent

```ts
interface CloseEvent extends Event {
    readonly code: number;
    readonly reason: string;
    readonly wasClean: boolean;
}
new CloseEvent(type: string, eventInitDict?: EventInit & { code?: number; reason?: string; wasClean?: boolean; }): CloseEvent
```

### MessageEvent

```ts
interface MessageEvent<T = unknown> extends Event {
    readonly data: T;
    readonly origin: string;
    readonly lastEventId: string;
}
interface MessageEvent<T = unknown> extends Event {
    readonly data: T;
    readonly origin: string;
    readonly lastEventId: string;
    /** The ports the message transferred, in the order of its transfer list. */
    readonly ports: readonly MessagePort[];
}
new MessageEvent<T = unknown>(type: string, eventInitDict?: EventInit & { data?: T; origin?: string; }): MessageEvent<T>
```

## Related

- [WebSocketStream](web-socket-stream.md)
- [EventSource](event-source.md)

# WebSocket

> A two-way connection to a server over the WebSocket protocol.

Source: https://skathi.land/web-platform/web-socket/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/WebSocket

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

- `send()` while `CONNECTING` throws `InvalidStateError`. While `CLOSING` or `CLOSED` it sends nothing but still adds to `bufferedAmount`.
- `close(code)` throws `InvalidAccessError` unless the code is 1000 or in 3000–4999, and `SyntaxError` for a reason over 123 UTF-8 bytes.
- `binaryType` defaults to `"blob"`. A message over 64 MiB closes the connection with code 1009.
- At most 64 sockets can be open at once: the next constructor throws `InvalidStateError`.
- The handshake sends no `Origin` header, offers no `permessage-deflate`, and carries the cookie jar's cookies for the URL. Open sockets close on `location.reload()`.

## Related

- [WebSocketStream](web-socket-stream.md)
- [EventSource](event-source.md)

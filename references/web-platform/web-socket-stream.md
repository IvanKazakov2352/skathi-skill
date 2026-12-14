# WebSocketStream

> A WebSocket connection exposed as readable and writable streams.

Source: https://skathi.land/web-platform/web-socket-stream/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/WebSocketStream
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/streams/socket.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Methods | `close` |
| Read-only properties | `url`, `opened`, `closed` |

## Examples

### Run a streaming RPC channel

```ts
const stop = new AbortController();
const wss = new WebSocketStream("wss://rpc.example.com/v2", {
  protocols: ["rpc.v2"],
  signal: stop.signal,
});
const { readable, writable } = await wss.opened;
const writer = writable.getWriter();
await writer.write(JSON.stringify({ method: "subscribe", room: "general" }));
for await (const message of readable) {
  handleRpc(typeof message === "string" ? JSON.parse(message) : message);
}
```

### Close with a code and wait for the result

```ts
wss.close({ closeCode: 4000, reason: "Signed out" });
try {
  const { closeCode, reason } = await wss.closed;
  console.info("Closed", closeCode, reason);
} catch (e) {
  console.warn("Connection dropped", e);
}
```

## Edge cases

- Binary messages arrive as `ArrayBuffer`, text messages as strings.
- If the connection never opens, `opened` rejects with a `NetworkError` DOMException. An unclean close rejects `closed` with one and errors `readable`.
- Aborting `signal`, cancelling `readable` or closing `writable` closes the socket.
- The socket keeps reading when your code stops: unread messages queue in memory instead of slowing the server. `write()` waits only once more than 1 MiB is buffered.
- A bad URL or protocol list throws synchronously, with the same error `new WebSocket` throws.

## Related

- [WebSocket](web-socket.md)
- [ReadableStream](readable-stream.md)

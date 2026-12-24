# Response

> The response to an HTTP request, with its status, headers and body.

Source: https://skathi.land/web-platform/response/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Response
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/fetch.rs)

## Syntax

```ts
interface Response {
    readonly ok: boolean;
    readonly status: number;
    readonly statusText: string;
    readonly url: string;
    readonly redirected: boolean;
    readonly type: string;
    readonly headers: Headers;
    readonly body: ReadableStream<Uint8Array<ArrayBuffer>> | null;
    readonly bodyUsed: boolean;
    json(): Promise<unknown>;
    text(): Promise<string>;
    arrayBuffer(): Promise<ArrayBuffer>;
    bytes(): Promise<Uint8Array<ArrayBuffer>>;
    blob(): Promise<Blob>;
    formData(): Promise<FormData>;
    clone(): Response;
}
```

## Behavior

- HTTP/1.1 and HTTP/2, with an HTTP cache and a cookie jar.
- Its body streams from the network, and can be a `ReadableStream` of your own.

## Examples

### Read a JSON page and its total count

```ts
const res = await fetch("https://api.example.com/v1/inbox?page=2");
const total = Number(res.headers.get("X-Total-Count") ?? 0);
const items = await res.json();
inbox.value = { items, total };
```

### Show the progress of a download

```ts
const res = await fetch("https://example.com/assets/map-tiles.bin");
const size = Number(res.headers.get("Content-Length"));
const parts: Uint8Array[] = [];
let read = 0;
for await (const chunk of res.body!) {
  parts.push(chunk);
  read += chunk.length;
  progress.value = size ? read / size : undefined;
}
const tiles = new Blob(parts);
```

### Answer requests from a test double

```ts
globalThis.fetch = async (input) => {
  const url = String(input instanceof Request ? input.url : input);
  if (url.endsWith("/v1/me")) return Response.json({ id: 7, name: "Ada" });
  return new Response("not found", { status: 404 });
};
```

## Edge cases

- A connection that breaks, a body shorter than its `Content-Length` and damaged compressed data fail the read with a `TypeError`. You never get part of a body as if it were all of it.
- A body you do not read holds its connection and at most 1 MiB of memory, until the response is garbage collected. A request that waits for such a connection starts a collection, so responses you have dropped do not hold it up. `res.body.cancel()` closes the connection at once.
- If you keep the responses of more than 70 requests to one HTTP/1.1 host and read none of them, or as many as an HTTP/2 server allows streams, the next request to it rejects with a `TypeError` after 15 seconds.
- `text()`, `json()`, `arrayBuffer()`, `bytes()`, `blob()` and `formData()` reject with a `TypeError` for a body over 512 MiB, counted after decompression. Read a larger one piece by piece from `res.body`.
- After `clone()`, what one copy has read waits in memory until the other reads it too.
- A `204`, `205` or `304` response has `body === null`, and `text()` resolves to `""`.
- `new Response(body, { status })` throws a `TypeError` for a status outside 200–599.
- `Response.error()` is the only response with `status` 0, and its `type` is `"error"`.

## Related

- [fetch](fetch.md)
- [Request](request.md)
- [Headers](headers.md)

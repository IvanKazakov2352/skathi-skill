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
    readonly headers: Headers;
    json(): Promise<unknown>;
    text(): Promise<string>;
    arrayBuffer(): Promise<ArrayBuffer>;
    blob(): Promise<Blob>;
}
```

## Additional instance members

| Kind | Members |
| --- | --- |
| Methods | `bytes`, `clone` |
| Read-only properties | `bodyUsed`, `body`, `type` |

## Behavior

- HTTP/1.1 and HTTP/2, with an HTTP cache and a cookie jar.

## Examples

### Read a JSON page and its total count

```ts
const res = await fetch("https://api.example.com/v1/inbox?page=2");
const total = Number(res.headers.get("X-Total-Count") ?? 0);
const items = await res.json();
inbox.value = { items, total };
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

- A `204`, `205` or `304` response has `body === null`, and `text()` resolves to `""`.
- `new Response(body, { status })` throws a `TypeError` for a status outside 200–599.
- `Response.error()` is the only response with `status` 0, and its `type` is `"error"`.

## Limitations

- Response bodies are buffered: `res.body` streams a body that has already arrived in full.
- A `ReadableStream` body is refused with a `TypeError` by `fetch`, `new Request()` and `new Response()`. Collect the chunks into a `Blob` and send that.
- Reading `res.body` marks the body used at once, so a later `res.text()` or `res.json()` rejects.

## Related

- [fetch](fetch.md)
- [Request](request.md)
- [Headers](headers.md)

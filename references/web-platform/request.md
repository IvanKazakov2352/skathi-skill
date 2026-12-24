# Request

> An HTTP request, as passed to `fetch`.

Source: https://skathi.land/web-platform/request/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Request
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/request.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Methods | `clone`, `text`, `json`, `arrayBuffer`, `blob`, `formData`, `bytes` |
| Read-only properties | `method`, `url`, `headers`, `redirect`, `credentials`, `mode`, `cache`, `integrity`, `keepalive`, `signal`, `bodyUsed` |

## Behavior

- HTTP/1.1 and HTTP/2, with an HTTP cache and a cookie jar.

## Examples

### Build an authenticated request once and send it

```ts
const save = new Request("https://api.example.com/v1/notes", {
  method: "POST",
  headers: { "Content-Type": "application/json", Authorization: "Bearer " + token },
  body: JSON.stringify({ title: "Draft", body: noteText }),
});
const res = await fetch(save);
```

### Log a request's body before sending it

```ts
async function send(req: Request): Promise<Response> {
  if (debugNetwork) {
    console.debug(req.method, req.url, await req.clone().text());
  }
  return fetch(req);
}
```

## Edge cases

- The method is uppercased: `method: "post"` reads back as `"POST"`.
- `new Request` throws a `TypeError` for the options that `fetch` refuses, where `fetch` rejects.
- A string body adds `Content-Type: text/plain;charset=UTF-8`, a `URLSearchParams` body adds `application/x-www-form-urlencoded;charset=UTF-8`, and a `FormData` body adds `multipart/form-data` with its boundary, unless you set `Content-Type` yourself.
- Reading the body a second time rejects with a `TypeError`, and `clone()` after a read throws one.

## Limitations

- A `ReadableStream` body is refused with a `TypeError` by `fetch` and `new Request()`. Collect the chunks into a `Blob` and send that.

## Related

- [fetch](fetch.md)
- [Response](response.md)
- [Headers](headers.md)

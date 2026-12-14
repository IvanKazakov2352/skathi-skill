# Headers

> A list of HTTP headers of a request or response.

Source: https://skathi.land/web-platform/headers/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Headers
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/headers.rs)

## Syntax

```ts
interface Headers {
    get(name: string): string | null;
    has(name: string): boolean;
}
```

## Additional instance members

| Kind | Members |
| --- | --- |
| Methods | `getSetCookie`, `set`, `append`, `delete`, `forEach`, `entries`, `keys`, `values` |

## Behavior

- HTTP/1.1 and HTTP/2, with an HTTP cache and a cookie jar.

## Examples

### Add an auth header to every API call

```ts
function apiHeaders(token: string): Headers {
  const h = new Headers({ Accept: "application/json" });
  h.set("Authorization", "Bearer " + token);
  h.append("X-Client", "desktop");
  return h;
}
```

### Log every response header

```ts
const res = await fetch(url);
for (const [name, value] of res.headers) {
  console.debug(name + ": " + value);
}
```

## Edge cases

- Names are case-insensitive and come back lowercased, and iteration is sorted by name.
- `append` on an existing name keeps both values, and `get` joins them with `, `.
- A value that contains CR or LF throws.
- `res.headers.get("set-cookie")` is `null` and `getSetCookie()` is `[]`: the cookie jar keeps them.

## Related

- [fetch](fetch.md)
- [Request](request.md)
- [Response](response.md)

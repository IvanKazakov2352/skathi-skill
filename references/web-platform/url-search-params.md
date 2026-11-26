# URLSearchParams

> Reads and writes the query string of a URL.

Source: https://skathi.land/web-platform/url-search-params/

- Kind: Interface (Networking)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/URLSearchParams

## Examples

### Post a form-encoded token request

```ts
const body = new URLSearchParams({
  grant_type: "refresh_token",
  refresh_token: refreshToken,
});
const res = await fetch("https://auth.example.com/oauth/token", { method: "POST", body });
```

### Read filters from a deep link

```ts
const params = new URL(deepLink).searchParams;
const tags = params.getAll("tag");
const page = Number(params.get("page") ?? "1");
showResults({ tags, page });
```

## Edge cases

- As a `fetch` body it sets `Content-Type: application/x-www-form-urlencoded;charset=UTF-8`, unless you set one.
- Changes made through `url.searchParams` write back to the URL's `search` and `href`.

## Related

- [URL](url.md)

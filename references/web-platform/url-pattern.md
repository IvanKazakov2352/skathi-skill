# URLPattern

> Matches URLs against a pattern and extracts their parts.

Source: https://skathi.land/web-platform/url-pattern/

- Kind: Interface (Networking)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/URLPattern
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/urlpattern.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Methods | `test`, `exec` |
| Read-only properties | `protocol`, `username`, `password`, `hostname`, `port`, `pathname`, `search`, `hash`, `hasRegExpGroups` |

## Examples

### Route deep links to views

```ts
const routes: [URLPattern, string][] = [
  [new URLPattern({ pathname: "/projects/:id" }), "project"],
  [new URLPattern({ pathname: "/projects/:id/files/*" }), "file"],
  [new URLPattern({ pathname: "/settings/:section?" }), "settings"],
];

function route(pathname: string) {
  for (const [pattern, view] of routes) {
    const match = pattern.exec({ pathname });
    if (match) return { view, params: match.pathname.groups };
  }
  return { view: "not-found", params: {} };
}
```

### Match API URLs across subdomains

```ts
const api = new URLPattern("https://*.example.com/v1/:resource");
if (api.test(request.url)) {
  const { resource } = api.exec(request.url)!.pathname.groups;
  console.debug("API call", resource);
}
```

## Edge cases

- A pattern string without a base, such as `"/users/:id"`, throws a `TypeError`. Pass a base URL as the second argument, or an object with `pathname`.
- `exec` returns `null` when nothing matches. An optional group that did not match is `undefined` in `groups`.
- `hasRegExpGroups` is `true` once any part uses a custom `(...)` group.

## Limitations

- Custom groups use Rust `regex` syntax: lookaround and backreferences are a `TypeError`.

## Related

- [URL](url.md)

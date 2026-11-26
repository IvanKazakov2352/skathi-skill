# Media types

> The kind of device a media query targets: `screen`, `print` or `all`.

Source: https://skathi.land/css/media-types/

- Kind: Feature (Media features)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `screen` | Supported | 0.2.0 |  |
| `all` | Supported | 0.2.0 |  |
| `print` | Supported | 0.2.0 | Never matches. |

## Examples

### Share a stylesheet with a web build

The `print` block parses and never applies, so a stylesheet written for a browser keeps working unchanged.

```css
@media screen and (min-width: 900px) {
  .layout {
    grid-template-columns: 240px 1fr;
  }
}

@media print {
  .toolbar {
    display: none;
  }
}
```

## Edge cases

- `not print` always matches, because `print` never does.
- `only screen` is the same as `screen`.
- An unknown media type such as `tv` or `speech` drops the whole `@media` block with an advisory instead of never matching.

## Related

- [@media](at-media.md)

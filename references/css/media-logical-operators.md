# Logical operators in media queries

> Combine, negate or list media queries with `and`, `or`, `not`, `only` and commas.

Source: https://skathi.land/css/media-logical-operators/

- Kind: Feature (Media features)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Guides/Media_queries/Using

## Examples

### Use a compact layout in a narrow or short window

```css
@media (max-width: 600px), (max-height: 420px) {
  .composer {
    padding: 6px;
  }
}

@media (prefers-color-scheme: dark) and (min-resolution: 2dppx) {
  .divider {
    background-color: #ffffff14;
  }
}

@media not all and (min-width: 900px) {
  .inspector {
    display: none;
  }
}
```

## Edge cases

- An invalid query in a comma-separated list never matches. Other queries still apply. Unknown features stay unknown under negation and produce an advisory.
- `or` works inside a query: `(width > 300px) or (prefers-reduced-motion: reduce)`.

## Related

- [@media](at-media.md)

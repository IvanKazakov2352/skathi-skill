# @media

> Applies styles only when a media query matches, such as a minimum window width.

Source: https://skathi.land/css/at-media/

- Kind: At-rule (At-rules)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media

## Behavior

- See the media features for what a query can test.

## Examples

### Collapse the sidebar in a narrow window

```css
.sidebar {
  width: 240px;
}
@media (max-width: 720px) {
  .sidebar {
    width: 56px;
  }
  .sidebar .label {
    display: none;
  }
}
```

### Follow the system's dark theme

```css
:root {
  --bg: #ffffff;
  --fg: #1d1f23;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #16181c;
    --fg: #e6e8eb;
  }
}
```

### Change the grid's column count with range syntax

```css
.gallery {
  display: grid;
  grid-template-columns: 1fr;
}
@media (600px <= width < 1000px) {
  .gallery {
    grid-template-columns: repeat(2, 1fr);
  }
}
@media (width >= 1000px) {
  .gallery {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

## Edge cases

- Each window answers for itself: at the same moment, one rule can take the narrow branch in a 380px popout and the wide branch in the main window.
- A matching `@media` block adds no specificity: an unconditional rule later in the sheet with the same specificity still wins.
- Nested `@media` blocks apply only when every level matches.
- `@media print` blocks parse and never apply, without an advisory; an unknown media type drops its block with one.

## Limitations

- A query that uses an unsupported feature drops its whole `@media` block, with an advisory.

## Related

- [@media (width)](media-width.md)
- [@media (prefers-color-scheme)](media-prefers-color-scheme.md)
- [Media types](media-types.md)

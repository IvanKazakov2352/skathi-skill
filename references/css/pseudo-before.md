# ::before

> Creates a pseudo-element as the first child of an element, rendered from `content`.

Source: https://skathi.land/css/pseudo-before/

- Kind: Pseudo-element (Generated content and lists)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::before

## Behavior

- A string `content` is supported, including `content: ""` boxes.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `:hover / :focus-visible before ::before` | Supported | 0.2.0 | Matches the originating element or an ancestor. |

## Examples

### Put a presence dot before a name

Changing the status attribute updates the dot's colour.

```css
.presence {
  display: flex;
  align-items: center;
  gap: 6px;
}
.presence::before {
  content: "";
  width: 8px;
  height: 8px;
  border-radius: 4px;
  background-color: #9aa0a6;
}
.presence[data-status="online"]::before {
  background-color: #1e8e3e;
}
```

## Edge cases

- Without a `content` declaration, or with `content: none` or `normal`, no box is generated, whatever its size and background.
- `:hover` and `:focus-visible` on the originating element or an ancestor update the generated box, including its layout.
- `transition` and `animation` do not run on the generated box; animate a real child element instead.
- The element's `text-transform` applies to the generated text.

## Related

- [::after](pseudo-after.md)
- [content](content.md)

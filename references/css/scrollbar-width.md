# scrollbar-width

> Sets the thickness of an element's scrollbars, or hides them.

Source: https://skathi.land/css/scrollbar-width/

- Kind: Property (Scrolling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scrollbar-width

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `thin` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |

## Examples

### Use thin scrollbars in a sidebar list

```css
.sidebar-list {
  height: 100%;
  overflow-y: auto;
  scrollbar-width: thin;
}
```

### Hide the scrollbar of a tab strip that still scrolls

```css
.tab-strip {
  display: flex;
  overflow-x: auto;
  scrollbar-width: none;
}
```

## Edge cases

- `auto` draws a 14px bar and `thin` an 8px one. Both are overlay bars drawn over the content, so neither takes layout space.
- `none` hides the bar only: the box still scrolls with the wheel and from script, and its `overscroll-behavior` still applies.
- Whether an idle bar fades away follows the platform's setting; on Windows that is "Automatically hide scroll bars".

## Related

- [scrollbar-color](scrollbar-color.md)
- [overflow](overflow.md)

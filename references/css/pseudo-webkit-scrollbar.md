# ::-webkit-scrollbar

> Styles a scrollbar and its parts in WebKit and Blink browsers.

Source: https://skathi.land/css/pseudo-webkit-scrollbar/

- Kind: Pseudo-element (Scrolling)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::-webkit-scrollbar

## Examples

### Instead: style a chat's scrollbar

```css
.chat-scroll {
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: #9aa0a6 transparent;
}
```

## Edge cases

- A rule with a `::-webkit-scrollbar` pseudo-element is dropped, with an advisory that points to `scrollbar-width` and `scrollbar-color`.

## Instead

Use `scrollbar-width` and `scrollbar-color`.

## Related

- [scrollbar-width](scrollbar-width.md)
- [scrollbar-color](scrollbar-color.md)

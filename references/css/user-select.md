# user-select

> Sets whether the user can select an element's text.

Source: https://skathi.land/css/user-select/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/user-select

## Behavior

- `contain` selects like `text`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `contain` | Partial | 0.2.0 | Behaves as `text`. |
| `none` | Supported | 0.2.0 |  |
| `text` | Supported | 0.2.0 |  |

## Examples

### Keep toolbar labels out of text selection

Everything in the toolbar ignores drag-selection except the path label, which opts back in.

```css
.toolbar {
  user-select: none;
}
.toolbar .path-label {
  user-select: text;
}
```

### Select an API key as one unit

```css
.api-key {
  font-family: monospace;
  user-select: all;
}
```

## Edge cases

- `auto` takes `none` or `all` from the parent and is `text` otherwise, so `text` on a descendant makes it selectable inside a `none` parent.
- A selection that touches a `user-select: all` element extends to cover all of it.
- Copying a selection that spans a `user-select: none` element leaves that element's text out.
- A press on `user-select: none` text starts no selection and keeps the current one.
- `-webkit-user-select` is read as `user-select`; `-moz-user-select` is not.

# State on an ancestor compound

> A user-action pseudo-class on an ancestor in a selector, such as `.menu:focus .item`.

Source: https://skathi.land/css/selector-ancestor-state/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Behavior

- Sibling selectors track interaction states on a preceding element, including negated states.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `:hover, :active on an ancestor` | Supported | 0.2.0 |  |
| `:focus, :focus-visible, :focus-within on an ancestor` | Supported | 0.3.0 |  |

## Examples

### Reveal row actions when the pointer is over the row

```css
.row .row-actions {
  opacity: 0;
  transition: opacity 120ms;
}
.row:hover .row-actions {
  opacity: 1;
}
```

### Light up the send button while the composer has focus

```css
.composer .send {
  background-color: #3a3f47;
}
.composer:focus-within .send {
  background-color: #4c8dff;
}
```

## Edge cases

- The nearest ancestor that matches the compound is the one whose state counts.
- A `transition` on the descendant's base rule animates changes driven by an ancestor's `:hover`, as in the first example; changes driven by an ancestor's focus apply at once.
- The state follows the hover path, so an overlay covering the ancestor takes the state away even where the ancestor's box is under the pointer.

## Limitations

- Only one ancestor per state.

## Related

- [:hover](pseudo-hover.md)
- [:active](pseudo-active.md)
- [:focus](pseudo-focus.md)
- [:focus-visible](pseudo-focus-visible.md)
- [:focus-within](pseudo-focus-within.md)

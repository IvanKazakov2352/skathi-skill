# margin

> Sets the space outside an element's border, on all four sides or each side.

Source: https://skathi.land/css/margin/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/margin

## Behavior

- Negative margins and `auto` margins are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `10px 20px` | Supported | 0.2.0 |  |

## Examples

### Push a toolbar's last buttons to the right

An `auto` margin in a flex row takes all the free space, so `.share` and every button after it move to the right edge.

```css
.toolbar {
  display: flex;
  gap: 4px;
}
.toolbar .share {
  margin-left: auto;
}
```

### Overlap avatars in a participant stack

```css
.participants {
  display: flex;
}
.participants .avatar {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 2px solid #1e1e22;
}
.participants .avatar + .avatar {
  margin-left: -8px;
}
```

## Edge cases

- In a `display: block` container, the bottom margin of one child and the top margin of the next collapse into one, and a first or last child's margin passes through a parent that has no padding, border or `overflow` on that side (and, at the bottom, no fixed height).
- Margins of flex and grid items never collapse.

## Related

- [margin-inline](margin-inline.md)
- [margin-block](margin-block.md)
- [padding](padding.md)

# overflow-wrap

> Sets whether an unbreakable word may break to keep it from overflowing its box.

Source: https://skathi.land/css/overflow-wrap/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/overflow-wrap

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `break-word` | Supported | 0.2.0 |  |

## Examples

### Wrap long links inside a chat bubble

```css
.bubble {
  max-width: 520px;
  padding: 8px 12px;
  overflow-wrap: break-word;
}

.bubble a {
  overflow-wrap: anywhere;
}
```

### Let a flex item holding a long path shrink

With `break-word` instead, the path would hold the row open at the width of its longest token.

```css
.file-row {
  display: flex;
  width: 240px;
}

.file-row .path {
  overflow-wrap: anywhere;
}
```

## Edge cases

- `anywhere` lowers a flex item's min-content width to one letter, so the item shrinks and wraps; `break-word` does not, so the item keeps the width of its longest word.
- It has no effect under `white-space: nowrap` or `pre`.

## Related

- [word-break](word-break.md)

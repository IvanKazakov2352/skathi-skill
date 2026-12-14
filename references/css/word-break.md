# word-break

> Sets where lines may break inside words.

Source: https://skathi.land/css/word-break/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/word-break

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `break-all` | Supported | 0.2.0 |  |

## Examples

### Break commit hashes anywhere in a narrow column

```css
.commit-hash {
  width: 120px;
  font-family: ui-monospace, monospace;
  word-break: break-all;
}
```

### Keep Japanese phrases together in a tooltip

```css
.tooltip-ja {
  max-width: 200px;
  word-break: keep-all;
}
```

## Edge cases

- `break-all` breaks between any two letters to fill each line, also in text that has spaces to break at.
- `keep-all` keeps CJK text from breaking between characters.
- `break-word`, the legacy value, breaks a long word as `overflow-wrap: break-word` does.

## Related

- [overflow-wrap](overflow-wrap.md)

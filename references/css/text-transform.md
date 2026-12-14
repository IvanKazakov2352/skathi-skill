# text-transform

> Changes the case of text: uppercase, lowercase or capitalized.

Source: https://skathi.land/css/text-transform/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-transform

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `uppercase` | Supported | 0.2.0 |  |

## Examples

### Uppercase a button label without changing its text

```css
.primary-button {
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.contact-name {
  text-transform: capitalize;
}
```

## Edge cases

- `capitalize` uppercases the first letter after white space and leaves the rest of each word as written: `mcDonald re-entry` shows as `McDonald Re-entry`.
- Copied text and `getSelection().toString()` have the transformed case; `textContent` keeps the text as written.

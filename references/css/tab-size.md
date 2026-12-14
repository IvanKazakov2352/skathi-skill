# tab-size

> Sets the width of a tab character.

Source: https://skathi.land/css/tab-size/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.8.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/tab-size

## Behavior

- A number is that many space widths of the tab's font, letter and word spacing included; a length is a fixed distance. Applies to text, `<textarea>` and `<sk-editor>`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `4` | Supported | 0.8.0 |  |
| `2.5` | Supported | 0.8.0 |  |
| `24px` | Supported | 0.8.0 |  |
| `1em` | Supported | 0.8.0 |  |

## Examples

### Indent code with four-space tabs

```css
.snippet {
  white-space: pre;
  font-family: ui-monospace, monospace;
  tab-size: 4;
}
```

## Edge cases

- Tabs show only where white space is kept: under `white-space: pre`, `pre-wrap` and `break-spaces`, in a `<textarea>` and in an `<sk-editor>`. Elsewhere a tab collapses to a space.
- A tab whose next stop is closer than half a space advances to the stop after it.
- `tab-size: 0` makes tabs zero width; a negative value is invalid.

## Limitations

- In wrapped text, tab stops are measured from the start of the hard line, not of each wrapped row.

## Related

- [white-space](white-space.md)

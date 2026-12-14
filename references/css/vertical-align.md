# vertical-align

> Moves an inline box up or down in its line of text.

Source: https://skathi.land/css/vertical-align/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/vertical-align

## Behavior

- Applies to the elements in a line of mixed inline content (text beside `<span>`, `<sup>`, `<img>`, an `inline-block`) and to the atoms of an `<sk-editor>`. The line grows to hold what moves.
- Not inherited. Ignored on block-level, flex and grid items, as in CSS.
- Places the items of a line of mixed inline content and the atoms of `<sk-editor>`. Ignored where CSS ignores it: on block-level, flex and grid items.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `baseline` | Supported | 0.2.0 | The box's baseline on the line's; a box with no text aligns its bottom edge. |
| `middle` | Supported | 0.2.0 | The box's middle at the baseline plus half the x-height of the line's text. |
| `text-top, text-bottom` | Supported | 0.2.0 | The box's top or bottom on the top or bottom of the line's font. |
| `top, bottom` | Supported | 0.2.0 | The box's top or bottom on the top or bottom of its line. |
| `sub, super` | Supported | 0.2.0 | `<sub>` and `<sup>` have them by default, with `font-size: smaller`. |
| `<length>, <percentage>` | Supported | 0.2.0 | Raises the box; a percentage is of its line height. A negative value lowers it. |
| `top` | Supported | 0.2.0 |  |
| `bottom` | Supported | 0.2.0 |  |
| `text-top` | Supported | 0.2.0 |  |
| `text-bottom` | Supported | 0.2.0 |  |
| `sub` | Supported | 0.2.0 |  |
| `super` | Supported | 0.2.0 |  |
| `4px` | Supported | 0.2.0 |  |
| `-0.2em` | Supported | 0.2.0 |  |
| `50%` | Supported | 0.2.0 |  |

## Examples

### Center custom emoji on the text of a chat composer

```css
sk-editor .emoji {
  width: 20px;
  height: 20px;
  vertical-align: middle;
}
```

### Footnote marks and an icon in a sentence

```html
<p>E = mc<sup>2</sup>, H<sub>2</sub>O
  <img src="info.svg" width="16" height="16" style="vertical-align: middle" />
</p>
```

## Edge cases

- An atom's baseline is its bottom edge, as for an image, even when the atom element holds text.
- In an editor, a `bottom` atom taller than its row pushes the row's baseline down and a `top` atom the row's bottom. In other lines, the text of a line with a tall `bottom` box stays at the top.
- `overflow: hidden` on an `inline-block` does not move its baseline to its bottom edge as CSS does; it still aligns by its first line.
- Tailwind's preflight sets `vertical-align: middle` together with `display: block` on images, so it changes nothing, as in a browser.

## Limitations

- A line of mixed inline content is a wrapping row of boxes: text wraps inside each element, not across elements, so a shifted `<span>` that wraps moves all its lines together.
- A box's baseline is its first line's; an `inline-block` with several lines aligns by its first, not its last.
- A `bottom` box taller than its line puts the line's text at the top, not the bottom.
- Table cells: there is no table layout.

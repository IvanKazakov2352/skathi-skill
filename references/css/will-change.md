# will-change

> Hints which properties of an element are expected to change.

Source: https://skathi.land/css/will-change/

- Kind: Property (Containment and hints)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/will-change

## Behavior

- `transform` (or `translate`, `scale`, `rotate`) makes the text of the element and its descendants move as one layer: under a moving translation it is resampled between pixels and keeps its place against the box, instead of stepping by whole device pixels down and by subpixel steps across. Once the transform has been still for 200 ms the text is drawn sharp at its new place.
- `transform` (or `translate`, `scale`, `rotate`) also makes the element contain its `position: fixed` descendants.
- Every other value is a hint and changes nothing.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `transform` | Supported | 0.2.0 |  |
| `auto` | Supported | 0.2.0 |  |
| `opacity` | Supported | 0.2.0 |  |

## Examples

### Slide a toast in without its text stepping

Without the hint each frame places the text on whole pixels, so it moves in 1px steps against the toast's border.

```css
.toast {
  will-change: transform;
  transition: transform 300ms ease-out;
}
```

## Edge cases

- `will-change: transform` or `opacity` does not make a stacking context, unlike in browsers.
- `getComputedStyle(el).getPropertyValue("will-change")` reads `auto` whatever you declare.

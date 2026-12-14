# text-shadow

> Adds shadows to text.

Source: https://skathi.land/css/text-shadow/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-shadow

## Behavior

- Several shadows, with blur, are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `1px 1px 2px red` | Supported | 0.2.0 |  |

## Examples

### Keep a caption legible over video

```css
.video-caption {
  color: #fff;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.8);
}
```

### Glow the active channel name

```css
.channel.active .channel-name {
  color: #fff;
  text-shadow:
    0 0 4px #58a6ff,
    0 0 12px rgba(88, 166, 255, 0.6);
}
```

### Fade a glow in on hover

```css
.play-label {
  text-shadow: 0 0 8px rgba(255, 196, 0, 0);
  transition: text-shadow 200ms ease-out;
}

.play-label:hover {
  text-shadow: 0 0 8px rgba(255, 196, 0, 0.9);
}
```

## Edge cases

- Shadows paint in list order with the first on top, all under the text.
- A shadow without a color takes each element's own `color`, so a child with another `color` casts a shadow in that color.
- A spread (a fourth length) or a negative blur drops the whole declaration with an advisory.
- A blur above `32px` logs an advisory: glyph shadows blur at most 64 device pixels. Use `filter: drop-shadow()` for a softer shadow.
- When two animated lists differ in length, a missing shadow fades from transparent.

## Limitations

- A list of more than four shadows snaps instead of animating.

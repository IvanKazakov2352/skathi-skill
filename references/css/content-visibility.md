# content-visibility

> Lets an element skip drawing and measuring its content.

Source: https://skathi.land/css/content-visibility/

- Kind: Property (Containment and hints)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/content-visibility

## Behavior

- Hidden ordinary boxes keep their own background and borders while omitting their content.
- Skips ordinary box content when hidden.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `visible` | Supported | 0.7.0 |  |
| `hidden` | Supported | 0.7.0 |  |
| `auto` | Not planned | 0.7.0 |  |

## Edge cases

- The hidden value skips the content of an ordinary box while preserving its border and background. An explicit size continues to apply. The auto value is unsupported.

## Limitations

- Automatic skipping and the native contents of replaced elements and dedicated controls are unsupported.

## Related

- [contain-intrinsic-size](contain-intrinsic-size.md)
- [contain](contain.md)
- [transition-behavior](transition-behavior.md)

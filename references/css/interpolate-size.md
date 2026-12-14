# interpolate-size

> Lets sizes animate to and from intrinsic keywords such as `auto`, `min-content` and `fit-content`.

Source: https://skathi.land/css/interpolate-size/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/interpolate-size

## Behavior

- Inherited: set `interpolate-size: allow-keywords` on `:root` and `height: auto` transitions, in `@keyframes` and in `element.animate()`, as if it were `calc-size(auto, size)`.
- Under `numeric-only`, the initial value, a keyword snaps.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `numeric-only` | Supported | 0.4.0 |  |
| `allow-keywords` | Supported | 0.4.0 |  |

## Limitations

- Only `auto` interpolates: `min-content`, `max-content` and `fit-content` are not sizes Skathi applies.

## Related

- [calc-size()](function-calc-size.md)
- [transition](transition.md)
- [height](height.md)

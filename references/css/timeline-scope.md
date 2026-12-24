# timeline-scope

> Sets which timeline names of its descendants an element looks up for its subtree.

Source: https://skathi.land/css/timeline-scope/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/timeline-scope

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none, all, --name` | Supported | 0.15.0 |  |
| `none` | Supported | 0.15.0 |  |
| `all` | Supported | 0.15.0 |  |
| `--a, --b` | Supported | 0.15.0 |  |

## Edge cases

- The root element looks up every name, so a name that is unique in the document needs no `timeline-scope`. Declare one where a component can appear more than once.
- A name inside a `timeline-scope` is not visible outside it.

## Related

- [scroll-timeline](scroll-timeline.md)
- [view-timeline](view-timeline.md)
- [animation-timeline](animation-timeline.md)

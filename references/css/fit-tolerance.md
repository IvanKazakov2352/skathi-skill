# fit-tolerance

> Sets how close a lane must be to the shortest lane to count as a tie.

Source: https://skathi.land/css/fit-tolerance/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Experimental on the web.

## Behavior

- Use `0` to always choose a shortest lane. A tie lets placement continue in order.
- Grid lanes placement threshold.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.14.0 | Allow a difference of up to 1em. |
| `infinite` | Supported | 0.14.0 | Place items in turn regardless of lane length. |
| `<length-percentage>` | Supported | 0.14.0 | Use a nonnegative value. Percentages use the content box width for columns and height for rows. |
| `0` | Supported | 0.14.0 |  |
| `5%` | Supported | 0.14.0 |  |
| `2px` | Supported | 0.14.0 |  |

## Related

- [display](display.md)
- [grid-lanes-direction](grid-lanes-direction.md)
- [grid-auto-flow](grid-auto-flow.md)

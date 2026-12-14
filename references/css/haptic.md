# haptic

> Binds a gesture to tactile feedback on a pointing device.

Source: https://skathi.land/css/haptic/

- Kind: Shorthand (Interaction)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- `haptic: press tick .4` sets the trigger, effect and intensity. Separate multiple bindings with commas. Theme variables can supply an effect and strength together.
- The closest styled control handles the interaction, including a click on a child icon. Use `none` to silence a binding. Explicitly setting `haptic: none` suppresses ancestor bindings for this subtree.
- Skathi gesture feedback.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.6.0 |  |
| `press tick 0.4` | Supported | 0.6.0 |  |
| `step tick 0.2, boundary edge 0.7` | Supported | 0.6.0 |  |
| `activate pattern(--confirm)` | Supported | 0.6.0 |  |

## Related

- [haptic-trigger](haptic-trigger.md)
- [haptic-effect](haptic-effect.md)
- [haptic-intensity](haptic-intensity.md)
- [haptic-target](haptic-target.md)
- [haptic-min-interval](haptic-min-interval.md)
- [@haptic-pattern](at-haptic-pattern.md)

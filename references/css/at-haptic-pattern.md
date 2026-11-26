# @haptic-pattern

> Defines a sequence of timed tactile pulses.

Source: https://skathi.land/css/at-haptic-pattern/

- Kind: At-rule (At-rules)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Name the sequence with a dashed identifier. Each time in ms or s specifies one pulse with optional intensity and sharpness. The binding's intensity multiplies each pulse.
- A trigger captures the device for the whole sequence. Retriggering the binding replaces its pending pulses. When the platform cannot prepare a generic pulse, the fallback descriptor requests one semantic effect.

## Related

- [haptic](haptic.md)
- [haptic-intensity](haptic-intensity.md)
- [haptic-sharpness](haptic-sharpness.md)

# haptic-trigger

> Chooses the interaction that requests feedback.

Source: https://skathi.land/css/haptic-trigger/

- Kind: Property (Interaction)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- press fires on primary pointer down. activate fires after an uncancelled activation, including Enter or Space on a native button. hover fires on entry.
- change follows a committed checkbox, radio, select or range value. step follows a change to a discrete range value. A boundary binding takes precedence at either reachable end.
- snap follows a new native scroll-snap destination reached by user input. A custom guide or drag control signals its own transition with appHaptics.trigger(element, 'snap', pointerId).
- Non-inherited list of gestures.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.6.0 |  |
| `press` | Supported | 0.6.0 |  |
| `step, boundary` | Supported | 0.6.0 |  |
| `hover, activate, change, snap` | Supported | 0.6.0 |  |

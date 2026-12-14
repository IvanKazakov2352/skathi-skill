# haptic-effect

> Selects tick, hint, align, edge, success, error, none or a named pattern.

Source: https://skathi.land/css/haptic-effect/

- Kind: Property (Interaction)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Lists pair by trigger position. A shorter list repeats. If an event appears twice, its last binding wins.
- tick prefers a step waveform, hint prefers hover, align prefers alignment and edge prefers a collision. Compatible devices can use a basic pulse as fallback.
- Semantic effect or named pulse sequence.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `tick` | Supported | 0.6.0 |  |
| `hint, align` | Supported | 0.6.0 |  |
| `pattern(--confirm)` | Supported | 0.6.0 |  |
| `none` | Supported | 0.6.0 |  |

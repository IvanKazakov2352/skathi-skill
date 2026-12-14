# haptic-intensity

> Sets a strength between zero and one.

Source: https://skathi.land/css/haptic-intensity/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: partial, macOS: partial, Linux: not planned
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Zero silences feedback on every device. Windows applies positive values on controllers that support intensity. Other controllers use their normal strength.
- Zero silences the effect. Positive values use the controller's intensity capability.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.6.0 |  |
| `0.4, 1` | Supported | 0.6.0 |  |

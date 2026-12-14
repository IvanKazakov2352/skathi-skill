# haptic-min-interval

> Spaces repeated requests from the same gesture, element and target.

Source: https://skathi.land/css/haptic-min-interval/

- Kind: Property (Interaction)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Defaults to 0ms. The interval applies to the entire sequence and leaves the timing between its pulses intact.
- Minimum time between requests for each element, trigger and target.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0ms` | Supported | 0.6.0 |  |
| `30ms, 0.2s` | Supported | 0.6.0 |  |

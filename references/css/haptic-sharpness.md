# haptic-sharpness

> Stores a waveform sharpness hint between zero and one.

Source: https://skathi.land/css/haptic-sharpness/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: partial, macOS: partial, Linux: not planned
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- Stored as a hint. Current AppKit and Windows pointing-device APIs use fixed waveform shapes.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.6.0 |  |
| `0.8` | Supported | 0.6.0 |  |
| `2` | Unsupported | 0.6.0 | Not applied by the app stylesheet mapper. |

## Limitations

- AppKit and Windows SimpleHapticsController use preset waveforms. Their public pointing-device APIs expose no sharpness adjustment.

# haptic-sharpness

> Stores a waveform sharpness hint between zero and one.

Source: https://skathi.land/css/haptic-sharpness/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: partial, macOS: partial, Linux: not planned
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Limitations

- AppKit and Windows SimpleHapticsController use preset waveforms. Their public pointing-device APIs expose no sharpness adjustment.

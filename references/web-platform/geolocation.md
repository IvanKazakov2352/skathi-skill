# Geolocation

> Reports the device's location.

Source: https://skathi.land/web-platform/geolocation/

- Kind: API (System integration)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Geolocation

## Edge cases

- `navigator.geolocation` is `undefined`, although `navigator.permissions.query({ name: "geolocation" })` answers.

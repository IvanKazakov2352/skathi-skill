# sceneToNits

> Scene light (1.0 at SDR white) to absolute nits and back, given the nits of SDR white.

Source: https://skathi.land/shaders/scene-to-nits/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
static const float SK_SCRGB_WHITE_NITS = 80.0;          // Windows scRGB
static const float SK_HDR_REFERENCE_WHITE_NITS = 203.0;  // BT.2408
float sceneToNits(float x, float sdrWhiteNits);
float nitsToScene(float nits, float sdrWhiteNits);       // and vector<float, N> forms
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float or vector` | Scene light, any sign. |
| `sdrWhiteNits` | `float` | Nits of SDR white; > 0. |

## Behavior

- The engine does not pass the display's SDR white level to effects; pick the one the content assumes. Video mastered to BT.2408 puts diffuse white at 203 nits.

## Related

- [pqEncode](pq-encode.md)

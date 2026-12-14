# sceneToNits

> Scene light (1.0 at SDR white) to absolute nits and back, given the nits of SDR white.

Source: https://skathi.land/shaders/scene-to-nits/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

/// Absolute nits from scene light with SDR white at `sdrWhiteNits` (80 in scRGB, 203 for HDR video). Any sign.
vector<float, N> sceneToNits<let N : int>(vector<float, N> x, float sdrWhiteNits);
/// Scalar `sceneToNits`.
float sceneToNits(float x, float sdrWhiteNits);
/// Scene light (1.0 at SDR white) from absolute nits. `sdrWhiteNits` > 0.
vector<float, N> nitsToScene<let N : int>(vector<float, N> nits, float sdrWhiteNits);
/// Scalar `nitsToScene`.
float nitsToScene(float nits, float sdrWhiteNits);
/// Nits of SDR white in scRGB (Windows HDR): 1.0 is 80 nits.
static const float SK_SCRGB_WHITE_NITS = 80.0;
/// Nits of SDR white BT.2408 recommends for HDR video (HDR reference white).
static const float SK_HDR_REFERENCE_WHITE_NITS = 203.0;
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float or vector` | Scene light, any sign. |
| `sdrWhiteNits` | `float` | Nits of SDR white; > 0. |

## Behavior

- The engine does not pass the display's SDR white level to effects; pick the one the content assumes. Video mastered to BT.2408 puts diffuse white at 203 nits.

## Related

- [pqEncode](pq-encode.md)

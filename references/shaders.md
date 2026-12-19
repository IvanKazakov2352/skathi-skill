# Shader library

> Public Slang modules for writing Skathi shaders and the signatures of built-in CSS effects.

Source: https://skathi.land/shaders/

An app's `--shading` effects are written in [Slang](https://shader-slang.org/) under `shaders/`.
They import Skathi's shader modules by name; `sk build`, `sk dev` and `sk check` provide them, so
there is nothing to install or copy into the app.

```slang
import sk;       // EffectInput and IEffect
import sk.color; // Color and colour-space conversions
```

The [shader library guide](guides/shader-library.md) walks through writing an effect with them.

To adjust a whole window after Skathi has drawn it, define [`finalColor`](guides/final-color.md)
in `shaders/render.slang`. The app can [set four vectors per window](window-api/set-final-color-params.md).

Shaders for `window.gpu` that an app imports from `.slang` files use the same modules apart from
`sk` and `sk.sample`, which read the inputs of a CSS effect: they import `sk.gpu` in place of `sk`,
and `sk.gpu.sample` for the kernels over a texture. A pass or compute kernel can be a single struct
that implements `IFullscreenPass` or `IComputeKernel`. The [GPU shaders guide](guides/gpu-shaders.md)
walks through writing one, its bind groups and vertex buffers, and how it ships.

| Module                                    | What it gives                                                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [`sk`](#sk)                               | Effect attributes, `IEffect`, pixel coordinates and backdrop sampling through `EffectInput`, and `SkTexture`. |
| [`sk.color`](#skcolor)                    | Colour-space conversions, mixing, contrast, colour differences, harmonies, spectra, kelvin and white balance. |
| [`sk.math`](#skmath)                      | `SK_PI`, `SK_TAU`, `floorMod`, `safeDiv`, `safeAtan2` and `remap`.                                            |
| [`sk.blend`](#skblend)                    | CSS blend modes with `blend<M>` and Porter-Duff compositing with `composite<Op>`.                             |
| [`sk.sdf`](#sksdf)                        | Distance fields for shapes, smooth unions, repetition, strokes and glows.                                     |
| [`sk.ease`](#skease)                      | CSS easing curves, stepped timing, springs and time envelopes.                                                |
| [`sk.noise`](#sknoise)                    | Hashes, Perlin, simplex and Worley noise, fractals, curl and dithering.                                       |
| [`sk.sample`](#sksample)                  | Blur kernels, dispersion, displacement, bicubic sampling and sharpening.                                      |
| [`sk.filter`](#sksample)                  | `ISampler` and the kernels themselves, which `sk.sample` and `sk.gpu.sample` re-export.                       |
| [`sk.light`](#sklight)                    | Normals, bevels, refraction, highlights, shadows and scattering.                                              |
| [`sk.tone`](#sktone)                      | Tone curves, ACES, AgX and PBR Neutral, bloom thresholds, exposure, soft clipping, nits and PQ/HLG encoding.  |
| [`sk.gpu`](#skgpu)                        | `window.gpu` shaders: `[SkShader]`, `[SkWorkgroup]`, field hints, `IFullscreenPass` and `IComputeKernel`.     |
| [`sk.gpu.fullscreen`](#skgpufullscreen)   | The fullscreen-triangle vertex stage.                                                                         |
| [`sk.gpu.sample`](#skgpusample)           | Blur pyramids, edges, Kuwahara and the `sk.sample` kernels over a texture and sampler.                        |
| [`sk.gpu.pack`](#skgpupack)               | Octahedral normals, linear depth, floats in RGBA8, RGBA8 and RGB9E5 in a `uint`.                              |
| [`sk.gpu.grid`](#skgpugrid)               | Grid indices and cells for compute dispatches, bounds, wrapping and clamping.                                 |
| [Built-in CSS effects](#built-in-effects) | Effect arguments, ranges and defaults for `--shading`.                                                        |

## Conventions

- **Colour encodings.** An `[SkColor]` parameter is straight-alpha, sRGB-encoded RGBA. Samples of
  the backdrop, the content and colour images are premultiplied and sRGB-encoded. `shade` returns
  premultiplied, sRGB-encoded RGBA unless the effect opts into straight alpha. `Color` names each of
  these in its constructors, so a conversion is never implicit. A `[SkBackdropLinear]` effect reads
  its backdrop and returns its result in premultiplied linear light instead, 1.0 at SDR white.
- **Units.** Lengths and `input.px` are device pixels; `input.local` runs 0..1 across the element.
  Hues are degrees.
- **Cost.** Modules are compiled into each effect that imports them, and only what the effect calls
  reaches its shader. A module costs a little compile time when imported, nothing at run time when
  unused.
- **Backends.** Every function gives the same result on DirectX 12, Metal and wgpu (Vulkan and
  DirectX 12), which the test suite checks case by case on each of them.

## sk

The contract every effect is written against: the attributes the compiler reads into the CSS schema, `IEffect`, `EffectInput` and its samplers, `SkTexture`, and the helpers that have always shipped with it. `import sk;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`[SkEffect]`](shaders/sk-effect.md) | Supported | all | 0.2.0 |  |
| [`[SkBackdrop]`](shaders/sk-backdrop.md) | Supported | all | 0.2.0 |  |
| [`[SkContent]`](shaders/sk-content.md) | Supported | all | 0.2.0 |  |
| [`[SkHistory]`](shaders/sk-history.md) | Supported | all | 0.2.0 |  |
| [`[SkDoc]`](shaders/sk-doc.md) | Supported | all | 0.2.0 |  |
| [`[SkDefault]`](shaders/sk-default.md) | Supported | all | 0.2.0 |  |
| [`[SkRange]`](shaders/sk-range.md) | Supported | all | 0.2.0 |  |
| [`[SkLength]`](shaders/sk-length.md) | Supported | all | 0.2.0 |  |
| [`[SkColor]`](shaders/sk-color.md) | Supported | all | 0.2.0 |  |
| [`SkColors`](shaders/sk-colors.md) | Supported | all | 0.13.0 |  |
| [`[SkOptional]`](shaders/sk-optional.md) | Supported | all | 0.2.0 |  |
| [`[SkSlot]`](shaders/sk-slot.md) | Supported | all | 0.2.0 |  |
| [`[SkBleed]`](shaders/sk-bleed.md) | Supported | all | 0.2.0 |  |
| [`[SkBackdropRadius]`](shaders/sk-backdrop-radius.md) | Supported | all | 0.2.0 |  |
| [`[SkBackdropReach]`](shaders/sk-backdrop-reach.md) | Supported | all | 0.9.0 |  |
| [`[SkBackdropLinear]`](shaders/sk-backdrop-linear.md) | Supported | all | 0.9.0 |  |
| [`[SkAnimated]`](shaders/sk-animated.md) | Supported | all | 0.2.0 |  |
| [`[SkAnimatedFor]`](shaders/sk-animated-for.md) | Supported | all | 0.2.0 |  |
| [`[SkPointer]`](shaders/sk-pointer.md) | Supported | all | 0.2.0 |  |
| [`[SkPointerTimes]`](shaders/sk-pointer-times.md) | Supported | all | 0.2.0 |  |
| [`[SkPress]`](shaders/sk-press.md) | Supported | all | 0.13.0 |  |
| [`[SkRelease]`](shaders/sk-release.md) | Supported | all | 0.13.0 |  |
| [`[SkLinear]`](shaders/sk-linear.md) | Supported | all | 0.2.0 |  |
| [`[SkQuality]`](shaders/sk-quality.md) | Supported | all | 0.7.0 |  |
| [`IEffect`](shaders/i-effect.md) | Supported | all | 0.2.0 |  |
| [`EffectInput`](shaders/effect-input.md) | Supported | all | 0.2.0 |  |
| [`EffectInput.backdropAt`](shaders/effect-input-backdrop-at.md) | Supported | all | 0.2.0 |  |
| [`EffectInput.pageBackdropAt`](shaders/effect-input-page-backdrop-at.md) | Supported | all | 0.2.0 |  |
| [`EffectInput.contentAt`](shaders/effect-input-content-at.md) | Supported | all | 0.2.0 |  |
| [`EffectInput.historyAt`](shaders/effect-input-history-at.md) | Supported | all | 0.2.0 |  |
| [`EffectInput.pxToUv`](shaders/effect-input-px-to-uv.md) | Supported | all | 0.2.0 |  |
| [`EffectInput.centered`](shaders/effect-input-centered.md) | Supported | all | 0.2.0 |  |
| [`EffectInput.aa`](shaders/effect-input-aa.md) | Supported | all | 0.2.0 |  |
| [`EffectInput.param`](shaders/effect-input-param.md) | Supported | all | 0.2.0 |  |
| [`SkTexture`](shaders/sk-texture.md) | Supported | all | 0.2.0 |  |
| [`sk_premultiply`](shaders/sk-premultiply.md) | Supported | all | 0.2.0 |  |
| [`sk_over`](shaders/sk-over.md) | Supported | all | 0.2.0 |  |
| [`sk_frame_to_linear`](shaders/sk-frame-to-linear.md) | Supported | all | 0.9.0 |  |
| [`sk_clamp_extended`](shaders/sk-clamp-extended.md) | Supported | all | 0.9.0 |  |
| [`sk_luma`](shaders/sk-luma.md) | Supported | all | 0.2.0 |  |
| [`sk_palette`](shaders/sk-palette.md) | Supported | all | 0.2.0 |  |
| [`sk_rotate`](shaders/sk-rotate.md) | Supported | all | 0.2.0 |  |
| [`sk_hash12`](shaders/sk-hash.md) | Supported | all | 0.2.0 |  |
| [`sk_value_noise`](shaders/sk-value-noise.md) | Supported | all | 0.2.0 |  |
| [`sk_pointer_presence`](shaders/sk-pointer-presence.md) | Supported | all | 0.2.0 |  |
| [`sk_quad_sdf`](shaders/sk-quad-sdf.md) | Supported | all | 0.2.0 |  |
| [`SkBounds`](shaders/sk-skbounds.md) | Supported | all |  |  |
| [`SkCorners`](shaders/sk-skcorners.md) | Supported | all |  |  |
| [`SkCornerShapes`](shaders/sk-skcornershapes.md) | Supported | all |  |  |

## sk.color

Colours with their encoding in the type: `Color` holds linear-light sRGB with straight alpha, constructors are named after what you hold, and conversions to sRGB, HSL, HSV, HWB, XYZ, Lab, LCH, OKLab and OKLCH follow CSS Color 4. Manipulation, `color-mix()`-style mixing, contrast, ΔE and harmonies; spectral colours from a wavelength or across a rainbow, black-body colour in kelvin, white balance, saturation about luminance and a heat-map ramp. `import sk.color;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Color`](shaders/color.md) | Supported | all | 0.9.0 |  |
| [`Color.fromSrgb`](shaders/color-from-srgb.md) | Supported | all | 0.9.0 |  |
| [`Color.fromPremultiplied`](shaders/color-from-premultiplied.md) | Supported | all | 0.9.0 |  |
| [`Color.fromLinear`](shaders/color-from-linear.md) | Supported | all | 0.9.0 |  |
| [`Color.fromHex`](shaders/color-from-hex.md) | Supported | all | 0.9.0 |  |
| [`Color.from`](shaders/color-from.md) | Supported | all | 0.9.0 |  |
| [`Color.toSrgb`](shaders/color-to-srgb.md) | Supported | all | 0.9.0 |  |
| [`Color.toPremultiplied`](shaders/color-to-premultiplied.md) | Supported | all | 0.9.0 |  |
| [`Color.toLinear`](shaders/color-to-linear.md) | Supported | all | 0.9.0 |  |
| [`Color.to`](shaders/color-to.md) | Supported | all | 0.9.0 |  |
| [`Color.lighten`](shaders/color-lighten.md) | Supported | all | 0.9.0 |  |
| [`Color.saturate`](shaders/color-saturate.md) | Supported | all | 0.9.0 |  |
| [`Color.grayscale`](shaders/color-grayscale.md) | Supported | all | 0.9.0 |  |
| [`Color.invert`](shaders/color-invert.md) | Supported | all | 0.9.0 |  |
| [`Color.rotate`](shaders/color-rotate.md) | Supported | all | 0.9.0 |  |
| [`Color.withAlpha`](shaders/color-with-alpha.md) | Supported | all | 0.9.0 |  |
| [`Color.mix`](shaders/color-mix.md) | Supported | all | 0.9.0 |  |
| [`ColorRamp`](shaders/color-ramp.md) | Supported | all | 0.13.0 |  |
| [`HueInterpolation`](shaders/hue-interpolation.md) | Supported | all | 0.9.0 |  |
| [`Color.luminance`](shaders/color-luminance.md) | Supported | all | 0.9.0 |  |
| [`Color.contrast`](shaders/color-contrast.md) | Supported | all | 0.9.0 |  |
| [`Color.brightness`](shaders/color-brightness.md) | Supported | all | 0.9.0 |  |
| [`Color.deltaEOK`](shaders/color-delta-e.md) | Supported | all | 0.9.0 |  |
| [`Color.triadic`](shaders/color-harmonies.md) | Supported | all | 0.9.0 |  |
| [`IColorSpace`](shaders/i-color-space.md) | Supported | all | 0.9.0 |  |
| [`convert`](shaders/convert.md) | Supported | all | 0.9.0 |  |
| [`Srgb`](shaders/srgb.md) | Supported | all | 0.9.0 |  |
| [`LinearSrgb`](shaders/linear-srgb.md) | Supported | all | 0.9.0 |  |
| [`Hsl`](shaders/hsl.md) | Supported | all | 0.9.0 |  |
| [`Hsv`](shaders/hsv.md) | Supported | all | 0.9.0 |  |
| [`Hwb`](shaders/hwb.md) | Supported | all | 0.9.0 |  |
| [`XyzD65`](shaders/xyz-d65.md) | Supported | all | 0.9.0 |  |
| [`XyzD50`](shaders/xyz-d50.md) | Supported | all | 0.9.0 |  |
| [`Lab`](shaders/lab.md) | Supported | all | 0.9.0 |  |
| [`Lch`](shaders/lch.md) | Supported | all | 0.9.0 |  |
| [`Oklab`](shaders/oklab.md) | Supported | all | 0.9.0 |  |
| [`Oklch`](shaders/oklch.md) | Supported | all | 0.9.0 |  |
| [`wavelengthToSrgb`](shaders/sk-color-wavelengthtosrgb.md) | Supported | all |  |  |
| [`spectrum`](shaders/sk-color-spectrum.md) | Supported | all |  |  |
| [`kelvinToSrgb`](shaders/sk-color-kelvintosrgb.md) | Supported | all |  |  |
| [`whiteBalance`](shaders/sk-color-whitebalance.md) | Supported | all |  |  |
| [`scaleSaturation`](shaders/sk-color-scalesaturation.md) | Supported | all |  |  |
| [`heatRamp`](shaders/sk-color-heatramp.md) | Supported | all |  |  |

## sk.math

The few helpers the other modules share: `SK_PI` and `SK_TAU`, a `floorMod` that wraps negatives upwards, a division that never yields infinity, an `atan2` defined at the origin, and range remapping. `import sk.math;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`SK_PI`](shaders/sk-pi.md) | Supported | all | 0.9.0 |  |
| [`floorMod`](shaders/floor-mod.md) | Supported | all | 0.9.0 |  |
| [`safeDiv`](shaders/safe-div.md) | Supported | all | 0.9.0 |  |
| [`safeAtan2`](shaders/safe-atan2.md) | Supported | all | 0.9.0 |  |
| [`remap`](shaders/remap.md) | Supported | all | 0.9.0 |  |

## sk.blend

CSS `mix-blend-mode` and Porter-Duff compositing on premultiplied colours, W3C formulas exactly: sixteen blend modes as types for `blend<M>`, fifteen operators for `composite<Op>`, and `Color` forms in sRGB-encoded or linear light. `import sk.blend;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`blend`](shaders/blend.md) | Supported | all | 0.9.0 |  |
| [`blendLinear`](shaders/blend-linear.md) | Supported | all | 0.9.0 |  |
| [`IBlendMode`](shaders/i-blend-mode.md) | Supported | all | 0.9.0 |  |
| [`Blend.Normal`](shaders/blend-normal.md) | Supported | all | 0.9.0 |  |
| [`Blend.Multiply`](shaders/blend-multiply.md) | Supported | all | 0.9.0 |  |
| [`Blend.Screen`](shaders/blend-screen.md) | Supported | all | 0.9.0 |  |
| [`Blend.Overlay`](shaders/blend-overlay.md) | Supported | all | 0.9.0 |  |
| [`Blend.Darken`](shaders/blend-darken.md) | Supported | all | 0.9.0 |  |
| [`Blend.Lighten`](shaders/blend-lighten.md) | Supported | all | 0.9.0 |  |
| [`Blend.ColorDodge`](shaders/blend-color-dodge.md) | Supported | all | 0.9.0 |  |
| [`Blend.ColorBurn`](shaders/blend-color-burn.md) | Supported | all | 0.9.0 |  |
| [`Blend.HardLight`](shaders/blend-hard-light.md) | Supported | all | 0.9.0 |  |
| [`Blend.SoftLight`](shaders/blend-soft-light.md) | Supported | all | 0.9.0 |  |
| [`Blend.Difference`](shaders/blend-difference.md) | Supported | all | 0.9.0 |  |
| [`Blend.Exclusion`](shaders/blend-exclusion.md) | Supported | all | 0.9.0 |  |
| [`Blend.Hue`](shaders/blend-hue.md) | Supported | all | 0.9.0 |  |
| [`Blend.Saturation`](shaders/blend-saturation.md) | Supported | all | 0.9.0 |  |
| [`Blend.Color`](shaders/blend-color.md) | Supported | all | 0.9.0 |  |
| [`Blend.Luminosity`](shaders/blend-luminosity.md) | Supported | all | 0.9.0 |  |
| [`composite`](shaders/composite.md) | Supported | all | 0.9.0 |  |
| [`ICompositeOp`](shaders/i-composite-op.md) | Supported | all | 0.9.0 |  |
| [`Composite.Clear`](shaders/composite-clear.md) | Supported | all | 0.9.0 |  |
| [`Composite.Copy`](shaders/composite-copy.md) | Supported | all | 0.9.0 |  |
| [`Composite.Destination`](shaders/composite-destination.md) | Supported | all | 0.9.0 |  |
| [`Composite.SourceOver`](shaders/composite-source-over.md) | Supported | all | 0.9.0 |  |
| [`Composite.DestinationOver`](shaders/composite-destination-over.md) | Supported | all | 0.9.0 |  |
| [`Composite.SourceIn`](shaders/composite-source-in.md) | Supported | all | 0.9.0 |  |
| [`Composite.DestinationIn`](shaders/composite-destination-in.md) | Supported | all | 0.9.0 |  |
| [`Composite.SourceOut`](shaders/composite-source-out.md) | Supported | all | 0.9.0 |  |
| [`Composite.DestinationOut`](shaders/composite-destination-out.md) | Supported | all | 0.9.0 |  |
| [`Composite.SourceAtop`](shaders/composite-source-atop.md) | Supported | all | 0.9.0 |  |
| [`Composite.DestinationAtop`](shaders/composite-destination-atop.md) | Supported | all | 0.9.0 |  |
| [`Composite.Xor`](shaders/composite-xor.md) | Supported | all | 0.9.0 |  |
| [`Composite.Lighter`](shaders/composite-lighter.md) | Supported | all | 0.9.0 |  |
| [`Composite.PlusLighter`](shaders/composite-plus-lighter.md) | Supported | all | 0.9.0 |  |
| [`Composite.PlusDarker`](shaders/composite-plus-darker.md) | Supported | all | 0.9.0 |  |

## sk.sdf

2D signed distance fields in pixels, the convention of `input.sd`: exact shapes from circles to stars, unions, smooth unions and cut-outs, mirroring and repetition, and antialiased fills, strokes, feathers, glows and normals. `import sk.sdf;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Sdf`](shaders/sdf.md) | Supported | all | 0.9.0 |  |
| [`ISdf`](shaders/i-sdf.md) | Supported | all | 0.9.0 |  |
| [`StrokeAlign`](shaders/stroke-align.md) | Supported | all | 0.9.0 |  |
| [`Sdf.circle`](shaders/sdf-circle.md) | Supported | all | 0.9.0 |  |
| [`Sdf.box`](shaders/sdf-box.md) | Supported | all | 0.9.0 |  |
| [`Sdf.roundedBox`](shaders/sdf-rounded-box.md) | Supported | all | 0.9.0 |  |
| [`Sdf.ellipse`](shaders/sdf-ellipse.md) | Supported | all | 0.9.0 |  |
| [`Sdf.segment`](shaders/sdf-segment.md) | Supported | all | 0.9.0 |  |
| [`Sdf.capsule`](shaders/sdf-capsule.md) | Supported | all | 0.9.0 |  |
| [`Sdf.triangle`](shaders/sdf-triangle.md) | Supported | all | 0.9.0 |  |
| [`Sdf.polygon`](shaders/sdf-polygon.md) | Supported | all | 0.9.0 |  |
| [`Sdf.star`](shaders/sdf-star.md) | Supported | all | 0.9.0 |  |
| [`Sdf.arc`](shaders/sdf-arc.md) | Supported | all | 0.9.0 |  |
| [`Sdf.ring`](shaders/sdf-ring.md) | Supported | all | 0.9.0 |  |
| [`Sdf.pie`](shaders/sdf-pie.md) | Supported | all | 0.9.0 |  |
| [`Sdf.halfPlane`](shaders/sdf-half-plane.md) | Supported | all | 0.9.0 |  |
| [`Sdf.cross`](shaders/sdf-cross.md) | Supported | all | 0.9.0 |  |
| [`Sdf.union`](shaders/sdf-union.md) | Supported | all | 0.9.0 |  |
| [`Sdf.intersection`](shaders/sdf-intersection.md) | Supported | all | 0.9.0 |  |
| [`Sdf.subtraction`](shaders/sdf-subtraction.md) | Supported | all | 0.9.0 |  |
| [`Sdf.xor`](shaders/sdf-xor.md) | Supported | all | 0.9.0 |  |
| [`Sdf.smoothUnion`](shaders/sdf-smooth-union.md) | Supported | all | 0.9.0 |  |
| [`Sdf.inflate`](shaders/sdf-inflate.md) | Supported | all | 0.9.0 |  |
| [`Sdf.outline`](shaders/sdf-outline.md) | Supported | all | 0.9.0 |  |
| [`Sdf.translate`](shaders/sdf-translate.md) | Supported | all | 0.9.0 |  |
| [`Sdf.rotate`](shaders/sdf-rotate.md) | Supported | all | 0.9.0 |  |
| [`Sdf.mirror`](shaders/sdf-mirror.md) | Supported | all | 0.9.0 |  |
| [`Sdf.repeat`](shaders/sdf-repeat.md) | Supported | all | 0.9.0 |  |
| [`Sdf.polarRepeat`](shaders/sdf-polar-repeat.md) | Supported | all | 0.9.0 |  |
| [`Sdf.scaled`](shaders/sdf-scaled.md) | Supported | all | 0.9.0 |  |
| [`Sdf.coverage`](shaders/sdf-coverage.md) | Supported | all | 0.9.0 |  |
| [`Sdf.stroke`](shaders/sdf-stroke.md) | Supported | all | 0.9.0 |  |
| [`Sdf.feather`](shaders/sdf-feather.md) | Supported | all | 0.9.0 |  |
| [`Sdf.glow`](shaders/sdf-glow.md) | Supported | all | 0.9.0 |  |
| [`Sdf.gradient`](shaders/sdf-gradient.md) | Supported | all | 0.9.0 |  |
| [`Sdf.roundedBoxGradient`](shaders/sdf-rounded-box-gradient.md) | Supported | all | 0.9.0 |  |

## sk.ease

Easing as CSS defines it, `cubic-bezier()`, `steps()` and `linear()`, the Penner set, a closed-form spring, and envelopes for effects timed by `input.time` and pointer times. `import sk.ease;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`IEasing`](shaders/i-easing.md) | Supported | all | 0.9.0 |  |
| [`CubicBezier`](shaders/cubic-bezier.md) | Supported | all | 0.9.0 |  |
| [`Steps`](shaders/steps.md) | Supported | all | 0.9.0 |  |
| [`StepPosition`](shaders/step-position.md) | Supported | all | 0.9.0 |  |
| [`LinearStops`](shaders/linear-stops.md) | Supported | all | 0.9.0 |  |
| [`Spring`](shaders/spring.md) | Supported | all | 0.9.0 |  |
| [`easeInQuad`](shaders/ease-quad.md) | Supported | all | 0.9.0 |  |
| [`easeInCubic`](shaders/ease-cubic.md) | Supported | all | 0.9.0 |  |
| [`easeInQuart`](shaders/ease-quart.md) | Supported | all | 0.9.0 |  |
| [`easeInQuint`](shaders/ease-quint.md) | Supported | all | 0.9.0 |  |
| [`easeInSine`](shaders/ease-sine.md) | Supported | all | 0.9.0 |  |
| [`easeInExpo`](shaders/ease-expo.md) | Supported | all | 0.9.0 |  |
| [`easeInCirc`](shaders/ease-circ.md) | Supported | all | 0.9.0 |  |
| [`easeInBack`](shaders/ease-back.md) | Supported | all | 0.9.0 |  |
| [`easeInElastic`](shaders/ease-elastic.md) | Supported | all | 0.9.0 |  |
| [`easeInBounce`](shaders/ease-bounce.md) | Supported | all | 0.9.0 |  |
| [`linearstep`](shaders/linearstep.md) | Supported | all | 0.9.0 |  |
| [`smootherstep`](shaders/smootherstep.md) | Supported | all | 0.9.0 |  |
| [`inverseSmoothstep`](shaders/inverse-smoothstep.md) | Supported | all | 0.9.0 |  |
| [`sincePress`](shaders/since-press.md) | Supported | all | 0.13.0 |  |
| [`sinceRelease`](shaders/since-release.md) | Supported | all | 0.13.0 |  |
| [`pressed`](shaders/pressed.md) | Supported | all | 0.13.0 |  |
| [`progress`](shaders/progress.md) | Supported | all | 0.9.0 |  |
| [`loop`](shaders/loop.md) | Supported | all | 0.9.0 |  |
| [`pingPong`](shaders/ping-pong.md) | Supported | all | 0.9.0 |  |
| [`pulse`](shaders/pulse.md) | Supported | all | 0.9.0 |  |
| [`attackHoldRelease`](shaders/attack-hold-release.md) | Supported | all | 0.9.0 |  |

## sk.noise

Procedural noise with documented ranges: integer PCG hashes identical on every GPU, Perlin, simplex and value noise in 2D and 3D with analytic derivatives, Worley cells, fractals (`fbm`, turbulence, ridged, domain warp, curl) over any noise type, and dither patterns. `import sk.noise;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`pcg`](shaders/pcg.md) | Supported | all | 0.9.0 |  |
| [`hash`](shaders/hash.md) | Supported | all | 0.9.0 |  |
| [`INoise`](shaders/i-noise.md) | Supported | all | 0.9.0 |  |
| [`Perlin`](shaders/perlin.md) | Supported | all | 0.9.0 |  |
| [`Simplex`](shaders/simplex.md) | Supported | all | 0.9.0 |  |
| [`ValueNoise`](shaders/value-noise.md) | Supported | all | 0.9.0 |  |
| [`worley`](shaders/worley.md) | Supported | all | 0.9.0 |  |
| [`worleyEdge`](shaders/worley-edge.md) | Supported | all | 0.9.0 |  |
| [`fbm`](shaders/fbm.md) | Supported | all | 0.9.0 |  |
| [`turbulence`](shaders/turbulence.md) | Supported | all | 0.9.0 |  |
| [`ridged`](shaders/ridged.md) | Supported | all | 0.9.0 |  |
| [`warp`](shaders/warp.md) | Supported | all | 0.9.0 |  |
| [`curl`](shaders/curl.md) | Supported | all | 0.9.0 |  |
| [`ign`](shaders/ign.md) | Supported | all | 0.9.0 |  |
| [`r2`](shaders/r2.md) | Supported | all | 0.9.0 |  |
| [`bayer`](shaders/bayer.md) | Supported | all | 0.9.0 |  |
| [`dither`](shaders/dither.md) | Supported | all | 0.9.0 |  |

## sk.sample

Kernels over the engine's samplers: Gaussian, box, disc, directional and radial blurs, chromatic aberration and dispersion, displacement, bicubic resampling, sharpening and mosaics, each with the reach to declare in `[SkBackdropReach]`. `import sk.sample;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`ISampler`](shaders/i-sampler.md) | Supported | all | 0.9.0 |  |
| [`uvToPx`](shaders/uv-to-px.md) | Supported | all | 0.9.0 |  |
| [`gaussian`](shaders/gaussian.md) | Supported | all | 0.9.0 |  |
| [`box`](shaders/box.md) | Supported | all | 0.9.0 |  |
| [`disc`](shaders/disc.md) | Supported | all | 0.9.0 |  |
| [`directional`](shaders/directional.md) | Supported | all | 0.9.0 |  |
| [`radial`](shaders/radial.md) | Supported | all | 0.9.0 |  |
| [`chromatic`](shaders/chromatic.md) | Supported | all | 0.9.0 |  |
| [`dispersion`](shaders/dispersion.md) | Supported | all | 0.9.0 |  |
| [`displace`](shaders/displace.md) | Supported | all | 0.9.0 |  |
| [`catmullRom`](shaders/catmull-rom.md) | Supported | all | 0.9.0 |  |
| [`sharpen`](shaders/sharpen.md) | Supported | all | 0.9.0 |  |
| [`pixelate`](shaders/pixelate.md) | Supported | all | 0.9.0 |  |
| [`mirrorRepeat`](shaders/mirror-repeat.md) | Supported | all | 0.9.0 |  |

## sk.light

Light for flat UI: normals from distances, bevels, height fields and normal maps; Fresnel and Snell refraction as a pixel offset; diffuse, Blinn-Phong, GGX, rim and anisotropic highlights; shadows that match CSS `box-shadow`; the Henyey-Greenstein phase function for light scattered in fog and haze. `import sk.light;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`screenGradient`](shaders/screen-gradient.md) | Supported | all | 0.9.0 |  |
| [`normalFromSlope`](shaders/screen-normal.md) | Supported | all | 0.9.0 |  |
| [`heightNormal`](shaders/height-normal.md) | Supported | all | 0.9.0 |  |
| [`unpackNormal`](shaders/unpack-normal.md) | Supported | all | 0.9.0 |  |
| [`bevelNormal`](shaders/bevel-normal.md) | Supported | all | 0.9.0 |  |
| [`fresnelSchlick`](shaders/fresnel-schlick.md) | Supported | all | 0.9.0 |  |
| [`refractDirection`](shaders/refract-direction.md) | Supported | all | 0.9.0 |  |
| [`refractionOffset`](shaders/refraction-offset.md) | Supported | all | 0.9.0 |  |
| [`Light`](shaders/light.md) | Supported | all | 0.9.0 |  |
| [`lambert`](shaders/lambert.md) | Supported | all | 0.9.0 |  |
| [`blinnPhong`](shaders/blinn-phong.md) | Supported | all | 0.9.0 |  |
| [`ggx`](shaders/ggx.md) | Supported | all | 0.9.0 |  |
| [`rim`](shaders/rim.md) | Supported | all | 0.9.0 |  |
| [`anisotropic`](shaders/anisotropic.md) | Supported | all | 0.9.0 |  |
| [`dropShadow`](shaders/drop-shadow.md) | Supported | all | 0.9.0 |  |
| [`edgeOcclusion`](shaders/edge-occlusion.md) | Supported | all | 0.9.0 |  |
| [`Surface`](shaders/surface.md) | Supported | all | 0.9.0 |  |
| [`addLight`](shaders/add-light.md) | Supported | all | 0.9.0 |  |
| [`henyeyGreenstein`](shaders/sk-light-henyeygreenstein.md) | Supported | all |  |  |

## sk.tone

Light above SDR white: Reinhard, extended Reinhard, filmic and ACES-fitted tone curves per channel or by luminance, the colour display transforms ACES RRT + ODT, AgX and Khronos PBR Neutral, a soft-knee bloom threshold and luminance compression, exposure in stops, a soft clip that rolls highlights into the headroom left, nits conversions, and PQ and HLG. Pairs with `[SkBackdropLinear]`. `import sk.tone;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`ITone`](shaders/i-tone.md) | Supported | all | 0.9.0 |  |
| [`Reinhard`](shaders/reinhard.md) | Supported | all | 0.9.0 |  |
| [`ReinhardExtended`](shaders/reinhard-extended.md) | Supported | all | 0.9.0 |  |
| [`Hable`](shaders/hable.md) | Supported | all | 0.9.0 |  |
| [`AcesFitted`](shaders/aces-fitted.md) | Supported | all | 0.9.0 |  |
| [`softClip`](shaders/tone-soft-clip.md) | Supported | all | 0.9.0 |  |
| [`perChannel`](shaders/tone-per-channel.md) | Supported | all | 0.9.0 |  |
| [`luminance709`](shaders/luminance709.md) | Supported | all | 0.9.0 |  |
| [`exposure`](shaders/exposure.md) | Supported | all | 0.9.0 |  |
| [`sceneToNits`](shaders/scene-to-nits.md) | Supported | all | 0.9.0 |  |
| [`pqEncode`](shaders/pq-encode.md) | Supported | all | 0.9.0 |  |
| [`hlgEncode`](shaders/hlg-encode.md) | Supported | all | 0.9.0 |  |
| [`acesRrtOdt`](shaders/sk-tone-acesrrtodt.md) | Supported | all |  |  |
| [`agx`](shaders/sk-tone-agx.md) | Supported | all |  |  |
| [`pbrNeutral`](shaders/sk-tone-pbrneutral.md) | Supported | all |  |  |
| [`softThreshold`](shaders/sk-tone-softthreshold.md) | Supported | all |  |  |
| [`compressLuminance`](shaders/sk-tone-compressluminance.md) | Supported | all |  |  |

## sk.gpu.fullscreen

The vertex half of a fullscreen pass written by hand: one triangle over the whole target from three vertices and no vertex buffer, with a 0..1 `uv` whose origin is the top-left corner. For a pass with several fragment entry points or targets; `IFullscreenPass` uses it for you. `import sk.gpu.fullscreen;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`FullscreenVarying`](shaders/sk-gpu-fullscreen-fullscreenvarying.md) | Supported | all |  |  |
| [`fullscreenVertex`](shaders/sk-gpu-fullscreen-fullscreenvertex.md) | Supported | all |  |  |

## sk.gpu.grid

Compute dispatch arithmetic: a cell's index in a row-major grid and back, in 2D and 3D, whether a cell lies inside (the guard for workgroups that overhang the grid), the cell's centre in 0..1, and neighbours wrapped round a ring or torus or held at the edge. `import sk.gpu.grid;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`gridIndex`](shaders/sk-gpu-grid-gridindex.md) | Supported | all |  |  |
| [`gridCell`](shaders/sk-gpu-grid-gridcell.md) | Supported | all |  |  |
| [`inGrid`](shaders/sk-gpu-grid-ingrid.md) | Supported | all |  |  |
| [`cellUv`](shaders/sk-gpu-grid-celluv.md) | Supported | all |  |  |
| [`wrapCell`](shaders/sk-gpu-grid-wrapcell.md) | Supported | all |  |  |
| [`clampCell`](shaders/sk-gpu-grid-clampcell.md) | Supported | all |  |  |

## sk.gpu.pack

Values in fewer bits for G-buffers and storage buffers: octahedral unit normals, depth back to view distance for normal, reversed and infinite projections, a float's bits in an `rgba8unorm` texel, RGBA8 in a `uint`, and HDR colour in the `rgb9e5ufloat` layout. `import sk.gpu.pack;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`encodeOctahedral`](shaders/sk-gpu-pack-encodeoctahedral.md) | Supported | all |  |  |
| [`decodeOctahedral`](shaders/sk-gpu-pack-decodeoctahedral.md) | Supported | all |  |  |
| [`linearDepth`](shaders/sk-gpu-pack-lineardepth.md) | Supported | all |  |  |
| [`linearDepthReversed`](shaders/sk-gpu-pack-lineardepthreversed.md) | Supported | all |  |  |
| [`linearDepthInfinite`](shaders/sk-gpu-pack-lineardepthinfinite.md) | Supported | all |  |  |
| [`floatToRgba8`](shaders/sk-gpu-pack-floattorgba8.md) | Supported | all |  |  |
| [`rgba8ToFloat`](shaders/sk-gpu-pack-rgba8tofloat.md) | Supported | all |  |  |
| [`packRgba8`](shaders/sk-gpu-pack-packrgba8.md) | Supported | all |  |  |
| [`unpackRgba8`](shaders/sk-gpu-pack-unpackrgba8.md) | Supported | all |  |  |
| [`packRgb9e5`](shaders/sk-gpu-pack-packrgb9e5.md) | Supported | all |  |  |
| [`unpackRgb9e5`](shaders/sk-gpu-pack-unpackrgb9e5.md) | Supported | all |  |  |

## sk.gpu.sample

Filter kernels over a texture and sampler (`TextureSource`, or any `ISampler`), for `window.gpu` passes: blur pyramids (13-read and Karis downsamples, tent and smooth upsamples, the dual filter), Sobel edges and the Kuwahara filter. It brings the kernels documented under `sk.sample` with it (Gaussian, box, disc, directional and radial blurs, chromatic aberration, dispersion, displacement, bicubic resampling, sharpening and mosaics): both modules re-export them from `sk.filter`. Points are in the source's pixels. `import sk.gpu.sample;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`TextureSource`](shaders/sk-gpu-sample-texturesource.md) | Supported | all |  |  |
| [`downsample13`](shaders/sk-gpu-sample-downsample13.md) | Supported | all |  |  |
| [`downsample13Karis`](shaders/sk-gpu-sample-downsample13karis.md) | Supported | all |  |  |
| [`upsampleTent`](shaders/sk-gpu-sample-upsampletent.md) | Supported | all |  |  |
| [`upsampleSmooth`](shaders/sk-gpu-sample-upsamplesmooth.md) | Supported | all |  |  |
| [`dualDown`](shaders/sk-gpu-sample-dualdown.md) | Supported | all |  |  |
| [`dualUp`](shaders/sk-gpu-sample-dualup.md) | Supported | all |  |  |
| [`sobel`](shaders/sk-gpu-sample-sobel.md) | Supported | all |  |  |
| [`kuwahara`](shaders/sk-gpu-sample-kuwahara.md) | Supported | all |  |  |

## sk.gpu

The contract of a `window.gpu` shader imported from a `.slang` file: `[SkShader]` entry points, `[SkWorkgroup]`, the field hints `[SkDefault]`, `[SkRange]` and `[SkColor]` that become the defaults of `writer()`, and the two pass interfaces. A struct that implements `IFullscreenPass` (`float4 shade(PassInput input)`) or `IComputeKernel` (`void run(uint3 id)`) is the whole shader: its fields are bind group 0, named after the struct (a struct without fields takes no group), and the build writes its entry points, which `loadShader` hands back as `vertex` and `fragment`, or `compute` with `dispatchSize(width, height, depth)`. `import sk.gpu;`

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`[SkShader]`](shaders/sk-gpu-skshader.md) | Supported | all |  |  |
| [`[SkWorkgroup]`](shaders/sk-gpu-skworkgroup.md) | Supported | all |  |  |
| [`[SkFeature]`](shaders/sk-gpu-skfeature.md) | Supported | all |  |  |
| [`[SkVertex]`](shaders/sk-gpu-skvertex.md) | Supported | all |  |  |
| [`[SkInstance]`](shaders/sk-gpu-skinstance.md) | Supported | all |  |  |
| [`[SkNormalized]`](shaders/sk-gpu-sknormalized.md) | Supported | all |  |  |
| [`[SkDynamic]`](shaders/sk-gpu-skdynamic.md) | Supported | all |  |  |
| [`[SkFormat]`](shaders/sk-gpu-skformat.md) | Supported | all |  |  |
| [`[SkUnfilterable]`](shaders/sk-gpu-skunfilterable.md) | Supported | all |  |  |
| [`[SkNonFiltering]`](shaders/sk-gpu-sknonfiltering.md) | Supported | all |  |  |
| [`PassInput`](shaders/sk-gpu-passinput.md) | Supported | all |  |  |
| [`IFullscreenPass`](shaders/sk-gpu-ifullscreenpass.md) | Supported | all |  |  |
| [`IComputeKernel`](shaders/sk-gpu-icomputekernel.md) | Supported | all |  |  |

## Built-in effects

CSS functions provided by the runtime for `--shading`. Parameter order, defaults and ranges come from the compiler's reflection of each effect.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`frost()`](shaders/builtin-frost.md) | Supported | all |  |  |
| [`noise()`](shaders/builtin-noise.md) | Supported | all |  |  |
| [`glow()`](shaders/builtin-glow.md) | Supported | all |  |  |

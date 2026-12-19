# --shading

> Applies one of Skathi's GPU shading effects to an element.

Source: https://skathi.land/css/shading/

- Kind: Property (Effects)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.
- Animates: interpolated.

## Behavior

- A custom property that browsers ignore.
- The effect applies only to the element that declares it. Its arguments can read inherited custom properties with `var()` and window values with `env()`.
- A [SkColors](../shaders/sk-colors.md) argument takes one or more space-separated colours, as in `gradient(red #fff var(--accent))`. Each list holds up to its declared capacity of 1–16 stops, with up to 32 across the effect. Matching counts interpolate per channel. If the count changes, only that list switches at halfway.
- Use `--shading: var(--panel-shading)` to read the whole effect from a custom property. Changes to the property update the effect.
- `sk build` compiles the effects in `shaders/` and includes them in the app. `sk dev` recompiles them when a shader changes. If compilation fails, the running app keeps the previous effects.
- The first frame that draws an effect creates its pipelines. Set [`"effects.prewarm"`](../sk-config.md#effects.prewarm) in sk.config.json to create them when the window opens.
- Build Windows effects on Windows for DXIL and DXBC, and Apple effects on a Mac with Xcode and the Metal Toolchain for metallib. Every target includes WGSL. For a cross-build, run `sk build --payload-only` for the target on a machine with its compiler, then pass the resulting `dist/<mode>/.sk/effects` directory to `sk build --prebuilt-effects <dir>` or `sk package --prebuilt-effects <dir>`.

## Examples

### Frost a floating panel

Set `--panel-tint` on a parent to tint all its panels. Remove it to restore the fallback color.

```css
.command-palette {
  border-radius: 14px;
  background: #ffffff1a;
  border: 1px solid #ffffff55;
  --shading: frost(0.85, 14px, var(--panel-tint, #cfe9ff1f));
}
```

### Grow a glow when a card is picked

Keep the `transition` on the base rule: one declared on a state rule is ignored.

```vue
<script setup lang="ts">
import { ref } from "vue";

const hot = ref(false);
</script>

<template>
  <div class="call-card" :class="{ hot }" @click="hot = !hot">Join call</div>
</template>

<style scoped>
.call-card {
  background: #1d2233;
  --shading: glow(#7fd4ff, 10px, 0.35);
  transition: --shading 420ms ease;
}
.call-card.hot {
  --shading: glow(#ff2d95, 34px, 1);
}
</style>
```

### Add film grain to a header

```css
.now-playing {
  background: #2b3350;
  --shading: noise(0.4, 2px, 18);
}
```

### Pass a palette between two scalar arguments

For an app effect with a [SkColors<12>](../shaders/sk-colors.md) field between the amount and length, the middle argument supplies four stops. Separate stops with spaces and arguments with commas. Exceeding the declared capacity drops the effect and reports the limit.

```css
.banner {
  --warm: #ff0000 #ff9900;
  --accent: rebeccapurple;
  --shading: grain(0.4, var(--warm) rgb(0 0 255 / 50%) var(--accent), 12px);
}
```

### Choose a pattern by name

For an [effect](../shaders/i-effect.md) with `enum Shape { Corners, SoftDots = 4 }`, `SoftDots`, `softdots`, `soft-dots` and `4` select the same case. Both spellings ignore ASCII case. An unknown name or number drops the effect and lists the choices.

```css
.tile {
  --shading: pattern(0.3, corners);
  transition: --shading 400ms linear;
}
.tile:hover {
  --shading: pattern(0.8, soft-dots);
}
```

### Declare how far a backdrop effect reads

A `[SkBackdrop]` effect may read the backdrop anywhere, so each frame it is drawn the renderer copies the whole window for it, and blurs the whole window when it has a `[SkBackdropRadius]`. With `[SkBackdropReach]` on a length parameter, only the drawn quad grown by that length is copied and blurred, so the cost follows the element instead of the window. A read beyond the reach returns the backdrop at the edge of that area. The attribute implies `[SkBackdrop]`, and an effect has at most one.

```slang
import sk;

[SkEffect("ripple-glass")]
struct RippleGlass : IEffect
{
    // Every read below lands at most `depth` outside the element.
    [SkLength] [SkBackdropReach] [SkDefault("12")] [SkRange(0.0, 48.0)]
    float depth;

    float4 shade(EffectInput input)
    {
        float2 bend = float2(sin(input.px.y * 0.2), cos(input.px.x * 0.2));
        return input.backdropAtPx(input.px + bend * depth);
    }
};
```

## Edge cases

- Built-in signatures: [`frost(<number:strength>, <length:radius>?, <color:tint>?)`](../shaders/builtin-frost.md), [`noise(<number:amount>, <length:scale>?, <number:speed>?)`](../shaders/builtin-noise.md), [`glow(<color>?, <length:radius>, <number:strength>)`](../shaders/builtin-glow.md). An app adds its own effect in `shaders/<name>.slang`. See [Writing effects with the shader library](../guides/shader-library.md).
- A number outside the effect's range is clamped, with an advisory: `frost(1.4)` runs at strength `1`.
- In an HDR window a backdrop effect, `frost` included, keeps the HDR light behind it instead of cutting it at SDR white. An effect marked `[SkBackdropLinear]` reads and returns linear light, blurs in it, and can shape highlights with [`sk.tone`](../shaders.md#sktone).
- Only one effect function applies; the others are dropped with an advisory.
- Skathi resolves `var()` and `env()` before checking the effect's argument types. A missing value without a fallback cancels the effect. A value of the wrong type still triggers the usual advisory.
- In transitions and animations of the same effect, an enum switches at 50% progress while numbers, lengths and colours interpolate. Different effects and changes to or from `none` cross-fade.

## Related

- [filter](filter.md)
- [effect-quality](effect-quality.md)

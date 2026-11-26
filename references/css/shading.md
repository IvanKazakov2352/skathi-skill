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
- It applies to its own element.

## Examples

### Frost a floating panel

```css
.command-palette {
  border-radius: 14px;
  background: #ffffff1a;
  border: 1px solid #ffffff55;
  --shading: frost(0.85, 14px, #cfe9ff1f);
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

- Built in are `frost(<strength>, <radius>?, <tint>?)`, `noise(<amount>, <scale>?, <speed>?)` and `glow(<color>?, <radius>, <strength>)`; an app adds its own as `shaders/<name>.slang`, written against the [shader library](../shaders.md) (`sk` and `sk.color`; see [Writing effects with the shader library](../guides/shader-library.md)).
- A number outside the effect's range is clamped, with an advisory: `frost(1.4)` runs at strength `1`.
- In an HDR window a backdrop effect, `frost` included, keeps the HDR light behind it instead of cutting it at SDR white. An effect marked `[SkBackdropLinear]` reads and returns linear light, blurs in it, and can shape highlights with [`sk.tone`](../shaders.md#sktone).
- Only one effect function applies; the others are dropped with an advisory.
- `var()` inside `--shading` is not resolved; the effect is skipped with an advisory.
- A transition between two values of the same effect interpolates its arguments; between different effects, or to and from `none`, it cross-fades.

## Related

- [filter](filter.md)
- [effect-quality](effect-quality.md)

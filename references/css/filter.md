# filter

> Applies graphical effects such as blur, drop shadows or color changes to an element.

Source: https://skathi.land/css/filter/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/filter

## Behavior

- `brightness()` and `grayscale()`, one `blur()`, one `drop-shadow()`, or one same-document SVG `url(#id)`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `blur()` | Partial | 0.2.0 | On a box with no children and a solid background. |
| `drop-shadow()` | Partial | 0.2.0 | On a box with an opaque solid background, and on inline `<svg>`. |
| `brightness()` | Supported | 0.15.0 |  |
| `grayscale()` | Supported | 0.15.0 |  |
| `url(#id)` | Supported | 0.2.0 | To an SVG `feColorMatrix`: one filter, in the same document. |
| `contrast()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `invert()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `sepia()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `saturate()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `hue-rotate()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `opacity()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `none` | Supported | 0.2.0 |  |
| `blur(2px)` | Supported | 0.2.0 |  |
| `brightness(2)` | Supported | 0.15.0 |  |
| `grayscale(1)` | Supported | 0.15.0 |  |
| `grayscale(1) brightness(1.5)` | Supported | 0.15.0 |  |
| `url(#f)` | Supported | 0.2.0 |  |
| `url(a.svg#f)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `sepia(1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `contrast(2)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `saturate(2)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `hue-rotate(10deg)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `invert(1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `opacity(0.5)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Blur a solid placeholder while an image loads

The box has no children and a solid background, which is what `blur()` needs.

```css
.thumb-placeholder {
  width: 120px;
  height: 80px;
  border-radius: 8px;
  background-color: #64748b;
  filter: blur(6px);
}
```

### Gray out an offline contact's avatar

The functions apply to everything the element paints: images, text, video and children.

```vue
<script setup lang="ts">
defineProps<{ src: string; online: boolean }>();
</script>

<template>
  <img :src="src" alt="" class="avatar" :class="{ offline: !online }" />
</template>

<style scoped>
.avatar {
  transition: filter 200ms;
}
.offline {
  filter: grayscale(1) brightness(0.8);
}
</style>
```

### Swap the red and blue of a preview

```vue
<template>
  <svg style="display: none">
    <filter id="swap" color-interpolation-filters="sRGB">
      <feColorMatrix type="matrix" values="0 0 1 0 0  0 1 0 0 0  1 0 0 0 0  0 0 0 1 0" />
    </filter>
  </svg>
  <img src="./preview.png" alt="" class="preview" />
</template>

<style scoped>
.preview {
  filter: url(#swap);
}
</style>
```

### Drop a shadow under an opaque floating panel

```css
.popover {
  border-radius: 10px;
  background-color: #18181b;
  filter: drop-shadow(0 6px 12px rgb(0 0 0 / 0.4));
}
```

## Edge cases

- On a blurred box, the blur is drawn as the box's own shadow, so it replaces the element's `box-shadow`.
- `drop-shadow()` adds to `box-shadow`, so both draw. Without a color, it takes the element's `color`.
- Functions apply in the order they are written, and a result above white is cut to white before the next one: on red, `brightness(2) grayscale(1)` gives a darker gray than `grayscale(1) brightness(2)`. While a window draws HDR, light above SDR white is scaled instead, up to the element's `dynamic-range-limit`.
- `grayscale()` above `1` counts as `1`. `brightness(0)` is black and `brightness()` has no upper limit. A negative value drops the whole declaration, with an advisory.
- Any value other than `none` makes a stacking context, and draws the element's text in grayscale antialiasing when it has a color function.
- Transitions, keyframes and `el.animate()` interpolate two lists function by function when the shorter one names the same functions in the same order as the start of the longer one; `none` goes with any list. Other pairs, and `url()`, switch without interpolating. In keyframes, only the list next to a `url()` is drawn.
- On an inline `<svg>`, `drop-shadow()` and the functions written before it change at once in a transition, and the ones after it interpolate.
- Only the first `blur()` and the first `drop-shadow()` apply; a second one is dropped with an advisory.
- `url(#id)` applies only when it is the only function in the list. The `<filter>` must hold one `feColorMatrix` with `type="matrix"`, 20 numbers and the `SourceGraphic` input; without `color-interpolation-filters="sRGB"`, the matrix runs in linear RGB, as in browsers.
- `getComputedStyle(el).filter` lists the functions that apply, in order.

## Limitations

- App stylesheets support `brightness()`, `grayscale()`, `blur()`, `drop-shadow()` and a local `url(#id)` referencing an SVG `feColorMatrix`. Color filters on SVG shapes must be set inside the SVG.

## Related

- [backdrop-filter](backdrop-filter.md)
- [--shading](shading.md)

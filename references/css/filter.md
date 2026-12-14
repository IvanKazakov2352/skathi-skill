# filter

> Applies graphical effects such as blur, drop shadows or color changes to an element.

Source: https://skathi.land/css/filter/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/filter

## Behavior

- One `blur()`, one `drop-shadow()` and one same-document SVG `url(#id)`; the colour functions are not applied.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `blur()` | Partial | 0.2.0 | On a box with no children and a solid background. |
| `drop-shadow()` | Partial | 0.2.0 | On a box with an opaque solid background, and on inline `<svg>`. |
| `url(#id)` | Supported | 0.2.0 | To an SVG `feColorMatrix`: one filter, in the same document. |
| `grayscale()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `brightness()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `contrast()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `invert()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `sepia()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `saturate()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `hue-rotate()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `opacity()` | Partial | 0.2.0 | Works on a shape inside SVG through its own style or filter attribute. For an app box, use `--shading`. |
| `blur(2px)` | Supported | 0.2.0 |  |
| `url(#f)` | Supported | 0.2.0 |  |
| `grayscale(1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `url(a.svg#f)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `sepia(1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `brightness(2)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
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

The app stylesheet can apply this matrix to the avatar. An SVG shape can also use `filter: grayscale(1)` in its own inline style.

```vue
<script setup lang="ts">
defineProps<{ src: string; online: boolean }>();
</script>

<template>
  <svg style="display: none">
    <filter id="grayscale" color-interpolation-filters="sRGB">
      <feColorMatrix type="matrix" values="0.2126 0.7152 0.0722 0 0 0.2126 0.7152 0.0722 0 0 0.2126 0.7152 0.0722 0 0 0 0 0 1 0" />
    </filter>
  </svg>
  <img :src="src" alt="" class="avatar" :class="{ offline: !online }" />
</template>

<style scoped>
.offline {
  filter: url(#grayscale);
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
- Only the first `blur()` and the first `drop-shadow()` apply; a second one is dropped with an advisory.
- `url(#id)` applies only when it is the only function in the list. The `<filter>` must hold one `feColorMatrix` with `type="matrix"`, 20 numbers and the `SourceGraphic` input; without `color-interpolation-filters="sRGB"`, the matrix runs in linear RGB, as in browsers.
- `getComputedStyle(el).filter` reads `none` whatever you declare.

## Limitations

- App stylesheets support `blur()`, `drop-shadow()` and a local `url(#id)` referencing an SVG `feColorMatrix`. Color filters on SVG shapes must be set inside the SVG.

## Related

- [backdrop-filter](backdrop-filter.md)
- [--shading](shading.md)

# border-radius

> Rounds the corners of an element's border box.

Source: https://skathi.land/css/border-radius/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-radius

## Behavior

- Lengths and `%` are supported, on the shorthand and the corner longhands.
- Overlapping radii shrink proportionally. Very large equal radii produce a circle or a pill.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `4px` | Supported | 0.2.0 |  |
| `50%` | Supported | 0.2.0 |  |

## Examples

### Round a card and clip its scrolling list

The rows clip at the card's curve before and after scrolling.

```css
.card {
  height: 320px;
  border-radius: 12px;
  overflow: auto;
  background: #18181b;
}
```

### Crop a profile picture to a circle

```vue
<script setup lang="ts">
defineProps<{ src: string; name: string }>();
</script>

<template>
  <div class="avatar">
    <img :src="src" :alt="name" />
  </div>
</template>

<style scoped>
.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  overflow: hidden;
}
.avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: inherit;
}
</style>
```

## Edge cases

- `9999px` makes a pill: each corner is capped at half the box's shorter side.
- `border-radius: inherit` takes the parent's radii, including from an inline `style`.
- A bordered scroller clips its content to the inner radius, inside the border.

## Limitations

- An elliptical corner is drawn as a circle of the smaller radius.
- Each corner is capped at half the box's shorter side.

## Related

- [corner-shape](corner-shape.md)
- [border-start-start-radius](border-start-start-radius.md)

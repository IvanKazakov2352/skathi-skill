# @keyframes

> Defines the intermediate steps of a CSS animation.

Source: https://skathi.land/css/at-keyframes/

- Kind: At-rule (At-rules)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@keyframes

## Examples

### Spin a loading indicator

```css
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.spinner {
  width: 16px;
  height: 16px;
  animation: spin 800ms linear infinite;
}
```

### Slide a toast in from below

The keyframes give only `from`, so the toast ends on its own `opacity` and `transform`.

```css
@keyframes toast-in {
  from {
    opacity: 0;
    transform: translateY(8px);
  }
}
.toast {
  animation: toast-in 200ms ease-out;
}
```

### Grow each meter bar to its own level

One `@keyframes` serves every bar: `var(--level)` resolves against each animating element.

```vue
<script setup lang="ts">
defineProps<{ levels: number[] }>();
</script>

<template>
  <div class="meters">
    <div v-for="(level, i) in levels" :key="i" class="bar" :style="{ '--level': level + '%' }" />
  </div>
</template>

<style scoped>
@keyframes grow {
  from {
    width: 0;
  }
  to {
    width: var(--level);
  }
}
.bar {
  height: 6px;
  background-color: #4c8dff;
  animation: grow 600ms ease-out forwards;
}
</style>
```

## Edge cases

- A missing `from` or `to` keyframe takes the element's own value, as in the toast example.
- A later `@keyframes` with the same name replaces an earlier one. One inside `@media` exists only in windows where the query holds, so a popout can run a different version than the main window.
- An unresolvable `var()` in a keyframe drops only that declaration, silently; the keyframe's other declarations still run.
- While the OS asks for reduced motion, CSS animations do not run: the element shows its own style and `animationend` does not fire.
- A declaration marked `!important` inside a keyframe is applied like the others; browsers ignore it.

## Related

- [animation](animation.md)
- [Web Animations (`element.animate()`)](feature-web-animations.md)

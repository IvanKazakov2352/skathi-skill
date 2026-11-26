# sin()

> Returns the sine of an angle.

Source: https://skathi.land/css/function-sin/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/sin

## Behavior

- Supported with constant arguments.

## Examples

### Place hour marks around a clock face

```vue
<template>
  <div class="clock-face">
    <span v-for="hour in 12" :key="hour" class="hour-mark" :style="{ '--angle': hour * 30 + 'deg' }" />
  </div>
</template>

<style>
.clock-face {
  position: relative;
  width: 160px;
  height: 160px;
}
.hour-mark {
  position: absolute;
  left: calc(50% + sin(var(--angle)) * 70px);
  top: calc(50% - cos(var(--angle)) * 70px);
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background-color: currentColor;
}
</style>
```

## Edge cases

- A plain number argument is taken as radians: `sin(1.5708)` is `1`.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.

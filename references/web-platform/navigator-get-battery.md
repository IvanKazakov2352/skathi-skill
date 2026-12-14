# navigator.getBattery

> Reports the battery's charge level and charging state.

Source: https://skathi.land/web-platform/navigator-get-battery/

- Kind: Method (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/getBattery

## Syntax

```ts
navigator.getBattery?(): Promise<BatteryManager>
```

## Examples

### Pause background sync on low battery

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";

const lowPower = ref(false);

onMounted(async () => {
  const battery = await navigator.getBattery();
  const update = () => (lowPower.value = !battery.charging && battery.level < 0.2);
  update();
  battery.addEventListener("levelchange", update);
  battery.addEventListener("chargingchange", update);
});
</script>

<template>
  <p v-if="lowPower" class="hint">Battery is low: background sync is paused.</p>
</template>
```

## Edge cases

- A machine without a battery reports `charging: true`, `level: 1`, `chargingTime: 0` and `dischargingTime: Infinity`.
- On Windows, `chargingTime` is `Infinity` until the battery is full.
- Every call returns the same promise and the same `BatteryManager`.

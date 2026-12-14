# navigator.permissions.query

> Reports the state of a permission.

Source: https://skathi.land/web-platform/navigator-permissions-query/

- Kind: Method (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Permissions/query

## Syntax

```ts
navigator.permissions.query(permissionDesc: { name: string; }): Promise<PermissionStatus>
```

## Examples

### Explain the microphone permission in settings

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";

const mic = ref<PermissionState>("prompt");

onMounted(async () => {
  const status = await navigator.permissions.query({ name: "microphone" as PermissionName });
  mic.value = status.state;
  status.addEventListener("change", () => (mic.value = status.state));
});
</script>

<template>
  <p v-if="mic === 'denied'">Microphone access is blocked. Turn it on in Settings.</p>
  <p v-else-if="mic === 'prompt'">You will be asked the first time you join a call.</p>
</template>
```

## Edge cases

- The names are `microphone`, `camera`, `display-capture`, `notifications`, `clipboard-read`, `clipboard-write` and `geolocation`. Any other name rejects with a `TypeError`.
- A capability the platform has no consent setting for reads `"denied"`.
- `query()` returns the same `PermissionStatus` for the same name, so two `onchange` assignments overwrite each other. Use `addEventListener`.
- On Windows, `clipboard-read` and `clipboard-write` are always `"granted"`.
- Dismissing the microphone prompt keeps the state at `"prompt"`. Block makes it `"denied"`, and the answer is kept across restarts.

# appCapture

> Lists the screens and windows that can be captured, with thumbnails, and reads or requests the capture permissions.

Source: https://skathi.land/app-api/app-capture/

- Kind: Property (Screen capture)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { appCapture } from "skathi:app";

appCapture.getSources(types?: string[], options?: { thumbnailSize?: { width: number; height: number }; withIcons?: boolean }): Promise<ScreenCaptureSource[]>
appCapture.setPendingSource(sourceId: string, includeAudio?: boolean): boolean
appCapture.permission(source: CaptureSource): CapturePermission
appCapture.requestPermission(source: CaptureSource): Promise<PermissionState>
appCapture.permissionHint(source: CaptureSource): string
```

## Behavior

- The building blocks of a screen-share picker: list the sources, show their thumbnails, remember the user's choice.
- The permission methods are [appPermissions](app-permissions.md) under capture names, with a hint text for a denial.
- With the environment variable `SK_MEDIA_CAPTURE=fake`, `getSources()` returns one synthetic 1920 × 1080 screen with a test pattern, for tests and machines without a display.

## Examples

### A screen picker

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";
import type { ScreenCaptureSource } from "@skathi-native/runtime";
import { appCapture } from "skathi:app";

const emit = defineEmits<{ pick: [id: string] }>();
const sources = ref<ScreenCaptureSource[]>([]);
const error = ref("");

onMounted(async () => {
  try {
    sources.value = await appCapture.getSources(["screen", "window"], { thumbnailSize: { width: 240, height: 135 } });
  } catch (e) {
    error.value = e instanceof Error ? e.message : String(e);
  }
});
</script>

<template>
  <p v-if="error">{{ error }}</p>
  <ul class="sources">
    <li v-for="source in sources" :key="source.id" @click="emit('pick', source.id)">
      <img v-if="source.thumbnailDataUrl" :src="source.thumbnailDataUrl" alt="" />
      <span>{{ source.name }}</span>
    </li>
  </ul>
</template>
```

## Limitations

- On Linux, `getSources()` rejects with `NotSupportedError`; the microphone reads `granted`, the camera and screen capture `unsupported`.

## Related

- [appCapture.getSources()](capture-get-sources.md)
- [appCapture.setPendingSource()](capture-set-pending-source.md)
- [appCapture.permission()](capture-permission.md)
- [appPermissions](app-permissions.md)

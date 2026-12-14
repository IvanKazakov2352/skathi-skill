# MediaDevices

> Access to the connected cameras and microphones.

Source: https://skathi.land/web-platform/media-devices/

- Kind: Interface (Graphics and media)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/MediaDevices
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/mediadevices.rs)

## Syntax

```ts
interface MediaDevices extends EventTarget {
    getUserMedia(constraints?: MediaStreamConstraints): Promise<MediaStream>;
    enumerateDevices(): Promise<MediaDeviceInfo[]>;
}
```

## Behavior

- Microphone, behind the app's permission prompt.

## Examples

### Build microphone and speaker pickers

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

const inputs = ref<MediaDeviceInfo[]>([]);
const outputs = ref<MediaDeviceInfo[]>([]);

async function refresh() {
  const devices = await navigator.mediaDevices.enumerateDevices();
  inputs.value = devices.filter((d) => d.kind === "audioinput");
  outputs.value = devices.filter((d) => d.kind === "audiooutput");
}
onMounted(() => {
  refresh();
  navigator.mediaDevices.addEventListener("devicechange", refresh);
});
onUnmounted(() => navigator.mediaDevices.removeEventListener("devicechange", refresh));
</script>

<template>
  <select><option v-for="d in inputs" :key="d.deviceId" :value="d.deviceId">{{ d.label || "Microphone" }}</option></select>
  <select><option v-for="d in outputs" :key="d.deviceId" :value="d.deviceId">{{ d.label }}</option></select>
</template>
```

### Play through the speaker the user chose

```ts
async function useSpeaker(audio: AudioContext, deviceId: string) {
  await audio.setSinkId(deviceId);
  localStorage.setItem("speaker", deviceId);
}
```

## Edge cases

- Each kind starts with a `deviceId: "default"` entry labelled `Default - <name>`.
- Until the microphone is granted, inputs show as one `audioinput` with an empty `deviceId` and `label`. Outputs are always named.
- `videoinput` never appears, and `groupId` is `""`.
- Nothing checks for `devicechange` until you add a listener.

## Limitations

- No camera yet.

## Types

### MediaDeviceInfo

```ts
interface MediaDeviceInfo {
    readonly kind: string;
    readonly deviceId: string;
    readonly label: string;
}
```

### MediaStreamConstraints

```ts
interface MediaStreamConstraints {
    audio?: boolean;
    video?: boolean;
}
```

## Related

- [getUserMedia](get-user-media.md)
- [MediaStream](media-stream.md)

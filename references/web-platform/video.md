# <video>

> Embeds a video player in the document.

Source: https://skathi.land/web-platform/video/

- Kind: Element (Graphics and media)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/HTML/Reference/Elements/video

## Behavior

- Plays.

## Examples

### Build custom playback controls

```vue
<script setup lang="ts">
import { ref } from "vue";

const video = ref<HTMLVideoElement | null>(null);
const playing = ref(false);
const progress = ref(0);

function toggle() {
  const el = video.value!;
  if (el.paused) el.play();
  else el.pause();
}
function onTime() {
  const el = video.value!;
  progress.value = el.duration ? el.currentTime / el.duration : 0;
}
</script>

<template>
  <video ref="video" src="assets/intro.mp4" poster="assets/intro.png" muted
    @playing="playing = true" @pause="playing = false" @timeupdate="onTime" />
  <button @click="toggle">{{ playing ? "Pause" : "Play" }}</button>
  <div class="bar"><div class="fill" :style="{ width: progress * 100 + '%' }" /></div>
</template>
```

### Fall back when this machine cannot decode a format

```ts
const player = document.querySelector("video")!;
if (player.canPlayType('video/mp4; codecs="hvc1"') === "") {
  player.src = "assets/intro-h264.mp4";
}
player.addEventListener("error", () => console.warn(player.error?.code, player.error?.message));
```

## Edge cases

- `play()` resolves at once and never rejects. Wait for `playing` to know playback started.
- `load()` does nothing and logs an advisory. To reload, clear `src` and set it again.
- `canPlayType` asks the system's decoders, so the answer can differ between machines.
- `error` is a plain `{ code, message }` object whose message names the decoder this machine is missing.

## Limitations

- `drawImage(video)` on a canvas draws nothing yet.

## Types

### HTMLMediaElement

```ts
interface HTMLMediaElement extends HTMLElement {
    src: string;
    currentTime: number;
    readonly duration: number;
    readonly paused: boolean;
    readonly ended: boolean;
    readonly seeking: boolean;
    readonly readyState: number;
    volume: number;
    muted: boolean;
    playbackRate: number;
    loop: boolean;
    autoplay: boolean;
    controls: boolean;
    readonly error: MediaError | null;
    load(): void;
    play(): Promise<void>;
    pause(): void;
    canPlayType(type: string): "" | "maybe" | "probably";
    readonly HAVE_NOTHING: 0;
    readonly HAVE_METADATA: 1;
    readonly HAVE_CURRENT_DATA: 2;
    readonly HAVE_FUTURE_DATA: 3;
    readonly HAVE_ENOUGH_DATA: 4;
}
new HTMLMediaElement(): HTMLMediaElement
readonly HTMLMediaElement.HAVE_NOTHING: 0
readonly HTMLMediaElement.HAVE_METADATA: 1
readonly HTMLMediaElement.HAVE_CURRENT_DATA: 2
readonly HTMLMediaElement.HAVE_FUTURE_DATA: 3
readonly HTMLMediaElement.HAVE_ENOUGH_DATA: 4
```

## Related

- [Canvas 2D](canvas-2d.md)

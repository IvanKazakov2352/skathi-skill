# appLaunch launch event

> Fires in the running app when the app is started again and the second launch is handed over.

Source: https://skathi.land/app-api/launch-event/

- Kind: Event (Launch)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.2.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appLaunch.addEventListener("launch", (event: SkLaunchEvent) => void)

interface SkLaunchEvent extends Event {
  readonly argv: readonly string[];
  readonly cwd: string;
  readonly url: string | null;
  readonly paths: readonly string[];
  readonly source: "second-instance" | "open-url" | "open-file";
}
```

## Behavior

- `argv`, `cwd` and `url` are the second launch's; `paths` are its file arguments resolved against its own working folder.
- `source` is `"open-url"` when the launch carries a link to a registered scheme, `"open-file"` when macOS asks the running app to open files (Finder, Open With, the Dock icon), and `"second-instance"` otherwise. For the two that come from macOS itself, `argv` is empty and `cwd` is `""`. A click on the Dock icon with no window shows the window without an event.
- After the event, `launchQueue`'s consumer receives the same launch as `LaunchParams`.
- The window is also brought to the front, unless `"raiseOnSecondInstance"` is `false`, either process runs with `SK_WINDOW_FOCUS=never`, or `SK_LAUNCH_RAISE=off` is set.
- Arguments and URLs come from whoever started the app: treat them as untrusted input.

## Examples

### Show the window again when the user starts the app

```vue
<script setup lang="ts">
import { onUnmounted, ref } from "vue";
import type { SkLaunchEvent } from "@skathi-native/runtime";
import { appLaunch, appWindow } from "skathi:app";

const opened = ref<string[]>([]);
function onLaunch(event: Event) {
  opened.value.push(...(event as SkLaunchEvent).paths);
  appWindow.show();
}
appLaunch.addEventListener("launch", onLaunch);
onUnmounted(() => appLaunch.removeEventListener("launch", onLaunch));
</script>

<template>
  <li v-for="path in opened" :key="path">{{ path }}</li>
</template>
```

## Limitations

- Fires for a second launch only with `"singleInstance": true`: otherwise each launch is its own process. On macOS files and links the system opens the app with arrive without it, since macOS keeps one instance of a bundle.

## Related

- [appLaunch.singleInstance](launch-single-instance.md)
- [appLaunch.url](launch-url.md)
- [appLaunch](app-launch.md)

# appShell.openExternal()

> Opens a URL with the app the system registers for its scheme: the browser for `https:`, the mail app for `mailto:`, and so on.

Source: https://skathi.land/app-api/shell-open-external/

- Kind: Method (Shell)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.9.0, Linux: supported since 0.2.0
- New in 0.9: macOS support arrived in 0.9.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appShell.openExternal(url: string): Promise<void>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `url` | `string` | An absolute URL with any scheme but `file:`. |

Returns: A promise that resolves once the shell has accepted the URL, not when the other app has finished opening it.

## Behavior

- Custom schemes (`zoommtg:`, `ms-settings:privacy`, another app's protocol) are allowed. Treat a URL built from user or network input with care: it starts whatever handles its scheme.
- On macOS, the promise settles once Launch Services has started the handling app or said why it could not.

## Examples

### Open a link in the default browser

```vue
<script setup lang="ts">
import { appShell } from "skathi:app";

const props = defineProps<{ href: string }>();
</script>

<template>
  <a :href="props.href" @click.prevent="appShell.openExternal(props.href)"><slot /></a>
</template>
```

## Edge cases

- A `file:` URL rejects with a `TypeError` that points to `openPath()`; so does a Windows path such as `C:\x`, which looks like a one-letter scheme.
- An empty URL, one that is not absolute, or one with a control character rejects with a `TypeError`.
- On Windows and macOS, a scheme no app handles rejects with `NotFoundError` (`ENOASSOC`).

## Limitations

- On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`.

## Related

- [appShell.openPath()](shell-open-path.md)
- [appShell](app-shell.md)
- [appLaunch.registerProtocol()](launch-register-protocol.md)

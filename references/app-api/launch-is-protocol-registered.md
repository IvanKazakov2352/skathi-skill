# appLaunch.isProtocolRegistered()

> Whether a custom scheme is registered to this app for the current user.

Source: https://skathi.land/app-api/launch-is-protocol-registered/

- Kind: Method (Launch)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: planned, Linux: planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appLaunch.isProtocolRegistered(scheme: string): boolean
```

| Parameter | Type | Description |
| --- | --- | --- |
| `scheme` | `string` | The scheme to check. |

Returns: `true` only when the scheme opens this app; `false` when it is free, belongs to another app, or is invalid.

## Examples

### A checkbox that shows the real state

```vue
<script setup lang="ts">
import { ref } from "vue";
import { appLaunch } from "skathi:app";

const registered = ref(appLaunch.isProtocolRegistered("notes"));
function toggle() {
  if (registered.value) appLaunch.unregisterProtocol("notes");
  else appLaunch.registerProtocol("notes");
  registered.value = appLaunch.isProtocolRegistered("notes");
}
</script>

<template>
  <label><input type="checkbox" :checked="registered" @change="toggle" /> Open notes:// links with this app</label>
</template>
```

## Limitations

- On macOS and Linux, `registerProtocol()` throws an `Error` named `NotSupportedError`, and the other two return `false`: not implemented yet.

## Related

- [appLaunch.registerProtocol()](launch-register-protocol.md)
- [appLaunch.unregisterProtocol()](launch-unregister-protocol.md)

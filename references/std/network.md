# network

> Reads what the OS knows about the connection: online, internet reachability, connection type, metered and roaming, with change events.

Source: https://skathi.land/std/network/

- Kind: Object (skathi:network)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { network } from "skathi:network";

/** `navigator.onLine`: the OS believes there is a network, not that the internet is reachable. */
readonly network.online: boolean
/** The OS's own connectivity check; Skathi sends no probe of its own. */
readonly network.internet: Internet
readonly network.type: ConnectionType
/** The connection is billed by use. `null`: the OS cannot tell. */
readonly network.metered: boolean | null
readonly network.roaming: boolean | null
readonly network.overDataLimit: boolean | null
network.addEventListener<K extends keyof NetworkEvents>(type: K, listener: (event: NetworkEvents[K]) => void, options?: boolean | AddEventListenerOptions): void
network.addEventListener(type: string, listener: EventListenerOrEventListenerObject | null, options?: boolean | AddEventListenerOptions): void
network.removeEventListener(type: string, listener: EventListenerOrEventListenerObject | null, options?: boolean | EventListenerOptions): void
network.dispatchEvent(event: Event): boolean

interface NetworkEvents {
    change: Event;
    online: Event;
    offline: Event;
}
```

## Behavior

- `network` is an `EventTarget`. Every property is read synchronously.
- `online` is `navigator.onLine`: the OS believes there is a network. A LAN without internet and a captive portal are both online.
- `internet` is the operating system's own connectivity check. Skathi sends no probe of its own; an app that needs its server checks its server. See [Internet](internet.md).
- `type` is the physical connection traffic takes. See [ConnectionType](connection-type.md).
- `navigator.connection` is the standard view of the same state: its `type` is always `network.type`. See [navigator.connection](../web-platform/navigator-connection.md).
- `metered` says the connection is billed by use. `metered`, `roaming` and `overDataLimit` are `null` when the OS cannot tell.
- On Windows, `metered` is `true` for a fixed or variable-cost connection and `false` for an unrestricted one. `roaming` and `overDataLimit` come from the same system cost hint.
- On macOS, `metered` is `true` on a connection the system marks as expensive, such as cellular or a personal hotspot. On Linux it is NetworkManager's metered setting, its guess included.
- `online` and `offline` fire together with `window`'s events of the same name. Each is followed by a `change` on `network`.
- `change` also fires when `internet`, `metered`, `roaming` or `overDataLimit` changes, and on macOS and Linux when `type` does.
- A change towards online is announced after 500 ms and a change towards offline after 1.5 s. A switch between networks that passes through no network inside that time fires neither `offline` nor `online`.

## Examples

### Sync less on a metered connection

```ts
import { network } from "skathi:network";

type SyncPolicy = "wifi-only" | "always";

declare function applyPolicy(policy: SyncPolicy): void;

function syncPolicy(): SyncPolicy {
  return network.metered || network.roaming ? "wifi-only" : "always";
}

applyPolicy(syncPolicy());
network.addEventListener("change", () => applyPolicy(syncPolicy()));
```

### Show an offline banner

```vue
<script setup lang="ts">
import { onBeforeUnmount, ref } from "vue";
import { network } from "skathi:network";

const online = ref(network.online);
const portal = ref(network.internet === "portal");

function update(): void {
  online.value = network.online;
  portal.value = network.internet === "portal";
}

network.addEventListener("change", update);
onBeforeUnmount(() => network.removeEventListener("change", update));
</script>

<template>
  <p v-if="!online">You are offline. Changes are saved on this computer.</p>
  <p v-else-if="portal">This network asks you to sign in before it gives internet access.</p>
</template>
```

## Edge cases

- No property throws. A value the OS cannot give reads as `"unknown"` or `null`, so test `metered === true`, not `metered !== false`, when the answer must be certain.
- `online: true` does not mean a server is reachable. A request can still fail.

## Limitations

- On macOS, `internet` reads `"none"` without a network and `"unknown"` with one: the system has no connectivity check to ask. `roaming` and `overDataLimit` read `null`.
- On Linux, `internet` and `metered` come from NetworkManager; on a system without it they read `"unknown"` and `null`. `roaming` and `overDataLimit` read `null`.
- Windows needs Windows 10 2004 or later. Before it `online` reads `true`, `internet` reads `"unknown"`, the three flags read `null` and no event fires.

## Related

- [Internet](internet.md)
- [ConnectionType](connection-type.md)
- [os](os.md)

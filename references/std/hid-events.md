# hid.onconnect

> `connect` and `disconnect` on the `hid` object, as a device sk.config.json allows comes and goes.

Source: https://skathi.land/std/hid-events/

- Kind: Object (skathi:hid)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/hid/watch.rs)

## Syntax

```ts
import { hid } from "skathi:hid";

hid.onconnect: ((event: HidDeviceEvent) => void) | null
hid.ondisconnect: ((event: HidDeviceEvent) => void) | null
hid.addEventListener(type: "connect" | "disconnect", listener: (event: HidDeviceEvent) => void): void

interface HidDeviceEvent extends Event {
  readonly device: HidDeviceInfo
}
```

## Behavior

- An event fires only for a device `hid.list()` would show. `event.device` is a [`HidDeviceInfo`](hid-device-info.md), and `hid.open(event.device)` opens it. A `disconnect` carries what its `connect` did.
- The system is watched from the first listener or handler to the last. A reload of the page removes the page's listeners and handlers, and the watch stops with them.
- On Linux the watch hears udev, so when `connect` fires the node's permissions are set; where uevents do not arrive, as in a Flatpak or a container, it watches `/dev`. On macOS it takes IOKit's notices, on Windows those of HID interfaces.
- `disconnect` on the module is about the system's devices. An open [`HidDevice`](hid-device.md) fires its own `disconnect` when it goes.

## Examples

### Reopen a device when it is plugged back in

```ts
import { hid, type HidDevice, type HidDeviceInfo } from "skathi:hid";

let device: HidDevice | null = null;

async function attach(info: HidDeviceInfo) {
  device = await hid.open(info);
  device.ondisconnect = () => (device = null);
}

hid.onconnect = (e) => attach(e.device);
const [present] = await hid.list();
if (present) await attach(present);
```

## Related

- [hid.list()](hid-list.md)
- [HidDeviceInfo](hid-device-info.md)
- [HidDevice](hid-device.md)

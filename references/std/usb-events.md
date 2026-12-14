# usb.onconnect

> `connect` and `disconnect` on the `usb` object, as a device sk.config.json allows comes and goes.

Source: https://skathi.land/std/usb-events/

- Kind: Object (skathi:usb)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/usb/watch.rs)

## Syntax

```ts
import { usb } from "skathi:usb";

usb.onconnect: ((event: UsbDeviceEvent) => void) | null
usb.ondisconnect: ((event: UsbDeviceEvent) => void) | null
usb.addEventListener(type: "connect" | "disconnect", listener: (event: UsbDeviceEvent) => void): void

interface UsbDeviceEvent extends Event {
  readonly device: UsbDeviceInfo
}
```

## Behavior

- An event fires only for a device `usb.list()` would show. `event.device` is a [`UsbDeviceInfo`](usb-device-info.md), and `usb.open(event.device)` opens it. A `disconnect` carries what its `connect` did.
- The system is watched from the first listener or handler to the last. A reload of the page removes the page's listeners and handlers, and the watch stops with them.
- `disconnect` on the module is about the system's devices. An open [`UsbDevice`](usb-device.md) fires its own `disconnect` when it goes.

## Examples

### Reopen a device when it is plugged back in

```ts
import { usb, type UsbDevice, type UsbDeviceInfo } from "skathi:usb";

let device: UsbDevice | null = null;
let turn = Promise.resolve();

// One open at a time: a device reported meanwhile waits its turn, and is skipped if one is open by then.
function attach(info: UsbDeviceInfo) {
  turn = turn
    .then(async () => {
      if (device) return;
      const opened = await usb.open(info);
      await opened.claimInterface(3).catch(async (e: unknown) => {
        await opened.close();
        throw e;
      });
      opened.ondisconnect = () => (device = null);
      device = opened;
    })
    .catch((e) => console.error("could not open the device", e));
  return turn;
}

usb.onconnect = (e) => void attach(e.device);
const [present] = await usb.list();
if (present) await attach(present);
```

## Related

- [usb.list()](usb-list.md)
- [UsbDeviceInfo](usb-device-info.md)
- [UsbDevice](usb-device.md)

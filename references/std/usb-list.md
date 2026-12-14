# usb.list()

> The USB devices there are that sk.config.json allows, with their interfaces and drivers.

Source: https://skathi.land/std/usb-list/

- Kind: Function (skathi:usb)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/usb/watch.rs)

## Syntax

```ts
import { usb } from "skathi:usb";

usb.list(filter?: UsbFilter): Promise<UsbDeviceInfo[]>
```

Returns: A [`UsbDeviceInfo`](usb-device-info.md) for each device a rule of `"permissions.usb"` allows, and only those `filter` picks.

## Behavior

- Without `"permissions.usb"` the list is empty. Hubs and security keys are never listed.
- Listing opens no device, so a device the user may not open is listed all the same, and `open()` answers `EACCES`.
- The system is asked on a thread of its own; the page goes on meanwhile.

## Examples

### Find a device by an interface class

sk.config.json: "permissions": { "usb": [{ "vendorId": "1209", "productId": "0001" }] }

```ts
import { usb } from "skathi:usb";

const [found] = await usb.list({ classCode: 0xff });
if (!found) throw new Error("plug the device in");
await using device = await usb.open(found);
```

## Edge cases

- `NotSupportedError`: the host was built without the `usb` feature.

## Related

- [UsbDeviceInfo](usb-device-info.md)
- [usb.onconnect](usb-events.md)
- [usb.open()](usb-open.md)

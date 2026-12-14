# usb.open()

> Opens a USB device sk.config.json allows, for control, bulk and interrupt transfers through the interfaces the app claims.

Source: https://skathi.land/std/usb-open/

- Kind: Function (skathi:usb)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/usb/watch.rs)

## Syntax

```ts
import { usb } from "skathi:usb";

usb.open(device: UsbDeviceInfo | UsbFilter): Promise<UsbDevice>

interface UsbFilter {
  vendorId?: number
  productId?: number
  serialNumber?: string
  classCode?: number      // the device's class or that of one of its interfaces
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `device` | `UsbDeviceInfo \| UsbFilter` | A [`UsbDeviceInfo`](usb-device-info.md) from `usb.list()` or a `connect` event, or a filter that picks exactly one of the devices the rules allow. A filter never allows more than the rules do. |

Returns: A [`UsbDevice`](usb-device.md) with no interface claimed yet.

## Behavior

- A device opens only if a rule of [`"permissions.usb"`](../sk-config.md#permissions) in sk.config.json names it: `{ "vendorId": "1209", "productId": "0001", "serialNumber": "SKPROBE01" }`, with the ids as four hex digits, as lsusb and Device Manager print them. `productId` and `serialNumber` may be left out, and `"interfaces": [3]` limits which interfaces the app may claim. A rule with no `productId` allows any device with that vendor id, whatever `interfaces` it gives, which `sk check` warns about (SK6011): ids such as `1209` (pid.codes), `16c0` (V-USB), `0483` (STM32) and `303a` (Espressif) are shared by many unrelated boards. `serialNumber` is compared exactly as the device reports it, except on Windows, which reports it in capitals and compares it without case. The rules are the same under `sk dev`. An app embedded in another program opens what that program allows with `Builder::allow_usb()`, and the `usb` feature of the `skathi` crate must be on.
- Interfaces of some classes have a module or a permission of their own, and `claimInterface()` refuses them with `EFORBIDDEN` unless the rule names the class in `"protectedInterfaces"`, every class among the alternate settings of the interface: `"audio"`, `"cdc"` (classes `02` and `0A`), `"dfu"`, `"hid"`, `"mass-storage"`, `"printer"`, `"smart-card"`, `"video"` and `"wireless"`. Each reaches past something else: a disk read block by block past `"permissions.fs"`, a serial port past `"permissions.serial"`, a firmware that replaces itself. `sk check` warns about every class a rule opens (SK6012). Prefer [`skathi:serial`](serial-open.md) for a CDC port and [`skathi:hid`](hid-open.md) for a HID interface.
- Some devices never open, whatever the rules say: hubs, and security keys (YubiKey, Nitrokey, SoloKey, Titan, OnlyKey, Feitian and the like), which are not listed either. A HID interface with a keyboard, a pointer, a touch screen or a security key among its collections is refused with `EFORBIDDEN` even with `"hid"` in `protectedInterfaces`, as it is in [`skathi:hid`](hid-open.md).
- A device is open once in this app: a second `open()` of it rejects with `EBUSY` until the first is closed. An interface is this app's alone while it is claimed; one a driver of the system or another program holds rejects with `EBUSY`.
- The device is looked up again once it is open, and one with other ids or another serial number than the listed one is refused with `EFORBIDDEN`.
- At most 16 devices are open at once; the next `open()` rejects with `EMFILE`.
- On Linux the device opens through its node in `/dev/bus/usb`, which most systems let only root write. A udev rule gives the user at the seat access: `SUBSYSTEM=="usb", ATTR{idVendor}=="1209", ATTR{idProduct}=="0001", TAG+="uaccess"` in `/etc/udev/rules.d/70-my-device.rules`, then `udevadm control --reload`, `udevadm trigger` and plug the device in again. `EACCES` names the rule the device needs. An interface a kernel driver holds rejects with `EBUSY` unless it is claimed with `{ detachKernelDriver: true }`; the driver gets it back on release or close. A mass-storage interface is refused with `EBUSY` either way while one of its disks is mounted, held by device-mapper, md or swap, or cannot be opened to check.
- A call rejects with an `Error` whose `code` says what happened and `osError` the system's own number: `"EFORBIDDEN"` (`NotAllowedError`: no rule names the device or the interface, the class is protected, or the request is one the device's setup keeps), `"ENOENT"` (`NotFoundError`: the device is gone, or no device fits the filter), `"EBUSY"` (`NoModificationAllowedError`: this app has it open, or a driver holds the interface), `"EACCES"` (the system does not let the user open it), `"EINVAL"` (`TypeError`: an interface that is not claimed, an endpoint it does not have, or 64 transfers already waiting on one), `"ENOTSUP"` (`NotSupportedError`), `"EMFILE"` (16 devices are open), `"ENODEV"` (`NetworkError`: the device was unplugged or reset), `"ETIMEDOUT"` (`TimeoutError`), `"ECANCELED"` (`AbortError`: the signal aborted the transfer, or the interface was released), `"EPIPE"` (the endpoint stalled) and `"EIO"` (`InvalidStateError`: a call after `close()`).
- `sk check` reports an import of `skathi:usb` in an app with no `"permissions.usb"` as the error SK6001, a rule without `productId` as the warning SK6011, a rule with `protectedInterfaces` as the warning SK6012, and a package in node_modules that imports it as the warning SK6005.

## Examples

### Open a device and claim its vendor interface

sk.config.json: "permissions": { "usb": [{ "vendorId": "1209", "productId": "0001" }] }

```ts
import { usb } from "skathi:usb";

await using device = await usb.open({ vendorId: 0x1209, productId: 0x0001 });
await device.claimInterface(3);
await device.transferOut(1, Uint8Array.of(0x01, 0x80));
const answer = await device.transferIn(1, 64, { timeout: 1000 });
```

## Edge cases

- `NotAllowedError` with `code` `"EFORBIDDEN"`: no rule names the device, or what opened is not the device that was listed.
- `NotFoundError`: the device is gone, or no device fits the filter.
- `TypeError` with `code` `"EINVAL"`: the filter fits several devices; the message lists them. Add `serialNumber`.
- `NoModificationAllowedError` with `code` `"EBUSY"`: this app has the device open.
- `NotSupportedError`: the host was built without the `usb` feature. Hosts that `sk build` uses have the feature.

## Related

- [UsbDevice](usb-device.md)
- [usb.list()](usb-list.md)
- [usb.onconnect](usb-events.md)

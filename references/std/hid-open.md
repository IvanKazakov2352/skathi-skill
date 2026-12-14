# hid.open()

> Opens a USB HID interface sk.config.json allows, with the collections its rules name: reports in and out, and feature reports.

Source: https://skathi.land/std/hid-open/

- Kind: Function (skathi:hid)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/hid/watch.rs)

## Syntax

```ts
import { hid } from "skathi:hid";

hid.open(device: HidDeviceInfo | HidFilter): Promise<HidDevice>

interface HidFilter {
  vendorId?: number
  productId?: number
  serialNumber?: string
  interface?: number
  usagePage?: number      // a device with a collection of this usage page
  usage?: number
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `device` | `HidDeviceInfo \| HidFilter` | A [`HidDeviceInfo`](hid-device-info.md) from `hid.list()` or a `connect` event, or a filter that picks exactly one of the devices the rules allow. A filter never allows more than the rules do. |

Returns: A [`HidDevice`](hid-device.md) with the collections the rules open.

## Behavior

- A device opens only if a rule of [`"permissions.hid"`](../sk-config.md#permissions) in sk.config.json names it: `{ "vendorId": "1209", "productId": "0001", "serialNumber": "SKPROBE01" }`, with the ids as four hex digits, as lsusb and Device Manager print them. `productId`, `serialNumber` and `interface` may be left out; `usagePage` and `usage` (four hex digits too) open only the top-level collections that have them, so `{ "vendorId": "046d", "usagePage": "ff00" }` opens a device's vendor collection and leaves the rest of it closed. `usage` goes with a `usagePage`, as a usage means something only on its page. A rule with no `productId` allows any device with that vendor id, whatever `interface` or `usagePage` it gives, which `sk check` warns about (SK6011): ids such as `1209` (pid.codes), `16c0` (V-USB), `0483` (STM32) and `303a` (Espressif) are shared by many unrelated boards. `serialNumber` is compared exactly as the device reports it, except on Windows, which reports it in capitals and compares it without case. The rules are the same under `sk dev`. An app embedded in another program opens what that program allows with `Builder::allow_hid()`, and the `hid` feature of the `skathi` crate must be on.
- Some collections never open, whatever the rules say, as they carry what the user types or proves: FIDO security keys (usage page `F1D0`), pointers, mice, keyboards, keypads and system controls (Generic Desktop `0001`, usages `01`, `02`, `06`, `07`, `80` to `8F` and `A0` to `B7`), touch screens and touch pads (Digitizer `000D`, usages `04` and `05`), and any collection whose input reports carry keys of the Keyboard page (`0007`), as a barcode scanner that types does. A collection is blocked too when a collection inside it has one of these usages, as a pointer inside a vendor collection is still a pointer. They are left out of `collections`, and a device with nothing else is not listed. On macOS a whole USB interface opens at once, so an interface with any of them is not listed, and opening it is refused with `EFORBIDDEN`, its other collections too.
- Only USB devices are listed and open. A Bluetooth or I²C HID device is not, nor a virtual one a driver makes up.
- The device is looked up by its id before it opens and again once it is open: bus, vendor and product ids, interface and collections must be the same, so a device plugged in where another was is refused with `EFORBIDDEN`.
- A device is open once in this app: a second `open()` of it rejects with `EBUSY` until the first is closed, and an `open()` made while it is still closing waits up to two seconds for it. Other programs can open it at the same time, as the system shares HID devices; each gets its own copy of the input reports, but a feature report one of them sets, the others see.
- Input reports the system queued before the open are discarded, so the first `inputreport` is one the device sent after it.
- At most 16 devices are open at once; the next `open()` rejects with `EMFILE`.
- On Linux a device opens through its `/dev/hidraw*` node, which most systems let only root open. A udev rule gives the user at the seat access to one interface: `SUBSYSTEM=="hidraw", SUBSYSTEMS=="usb", ATTRS{modalias}=="usb:v1209p0001*", ATTRS{bInterfaceNumber}=="02", TAG+="uaccess"` (the ids in capitals, as the kernel writes them) in `/etc/udev/rules.d/70-my-device.rules`, then `udevadm control --reload` and plug the device in again. Name the interface: a device that is also a keyboard has a node for that interface too, and a rule by the ids alone opens it to every program the user runs, keystrokes and passwords included. `EACCES` names the rule the device needs.
- A call rejects with an `Error` whose `code` says what happened and `osError` the system's own number: `"EFORBIDDEN"` (`NotAllowedError`: no rule names the device, the collection is blocked, or what opened is not what was checked), `"ENOENT"` (`NotFoundError`: the device is gone, or no device fits the filter), `"EBUSY"` (`NoModificationAllowedError`: this app has it open), `"EACCES"` (the system does not let the user open it), `"EINVAL"` (`TypeError`: a report the device does not have, or data too long for it), `"ENOTSUP"` (`NotSupportedError`), `"EMFILE"` (16 devices are open), `"ENODEV"` (`NetworkError`: the device was unplugged), `"ETIMEDOUT"` (`TimeoutError`: the device did not answer in time) and `"EIO"` (`InvalidStateError`: a call after `close()`).
- `sk check` reports an import of `skathi:hid` in an app with no `"permissions.hid"` as the error SK6001, a rule without `productId` as the warning SK6011, and a package in node_modules that imports it as the warning SK6005.

## Examples

### Open a device by its ids

sk.config.json: "permissions": { "hid": [{ "vendorId": "1209", "productId": "0001" }] }

```ts
import { hid } from "skathi:hid";

await using device = await hid.open({ vendorId: 0x1209, productId: 0x0001 });
device.oninputreport = (e) => console.log(e.reportId, e.data);
await device.sendReport(1, Uint8Array.of(0x01, 0x80));
```

## Edge cases

- `NotAllowedError` with `code` `"EFORBIDDEN"`: no rule names the device, every collection it has is blocked or left out by `usagePage`, or what opened is not the device that was listed.
- `NotFoundError`: the device is gone, or no device fits the filter.
- `TypeError` with `code` `"EINVAL"`: the filter fits several devices; the message lists them. Add `serialNumber` or `interface`.
- `TypeError`: the filter has `usage` without `usagePage`.
- `NoModificationAllowedError` with `code` `"EBUSY"`: this app has the device open.
- `NotSupportedError`: the host was built without the `hid` feature. Hosts that `sk build` uses have the feature.

## Related

- [HidDevice](hid-device.md)
- [hid.list()](hid-list.md)
- [hid.onconnect](hid-events.md)

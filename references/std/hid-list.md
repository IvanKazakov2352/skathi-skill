# hid.list()

> The USB HID interfaces there are that sk.config.json allows, with their collections and reports.

Source: https://skathi.land/std/hid-list/

- Kind: Function (skathi:hid)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/hid/watch.rs)

## Syntax

```ts
import { hid } from "skathi:hid";

hid.list(filter?: HidFilter): Promise<HidDeviceInfo[]>
```

Returns: A [`HidDeviceInfo`](hid-device-info.md) for each USB HID interface a rule of `"permissions.hid"` allows, with the collections the rules open, and only those `filter` picks.

## Behavior

- Without `"permissions.hid"` the list is empty. A device all of whose collections are blocked is not listed.
- Listing opens no device, so a device the user may not open is listed all the same, and `open()` answers `EACCES`.
- The system is asked on a thread of its own; the page goes on meanwhile.

## Examples

### Find the vendor collection of a device

sk.config.json: "permissions": { "hid": [{ "vendorId": "046d", "usagePage": "ff00" }] }

```ts
import { hid } from "skathi:hid";

const [found] = await hid.list({ usagePage: 0xff00 });
if (!found) throw new Error("plug the device in");
await using device = await hid.open(found);
```

## Edge cases

- `NotSupportedError`: the host was built without the `hid` feature.

## Related

- [HidDeviceInfo](hid-device-info.md)
- [hid.onconnect](hid-events.md)
- [hid.open()](hid-open.md)

# serial.list()

> The serial ports there are that sk.config.json allows, with what USB says of their devices.

Source: https://skathi.land/std/serial-list/

- Kind: Function (skathi:serial)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/serial/watch.rs)

## Syntax

```ts
import { serial } from "skathi:serial";

serial.list(): Promise<SerialPortInfo[]>
```

Returns: A [`SerialPortInfo`](serial-port-info.md) for each port with a device behind it that a rule of `"permissions.serial"` allows, by path.

## Behavior

- A port is listed when a rule names its path or one of its `aliases`, or a `usb` rule names its device. Without `"permissions.serial"` the list is empty.
- Only ports `serial.open()` would take are listed: on Linux a tty with a device in sysfs and a node in `/dev`, less the placeholders the kernel keeps for on-board UARTs that are not fitted; on macOS the `/dev/cu.*` callout devices IOKit lists; on Windows the ports under `HARDWARE\DEVICEMAP\SERIALCOMM`.
- The system is asked on a thread of its own; the page goes on meanwhile.

## Examples

### Offer the boards that are plugged in

sk.config.json: "permissions": { "serial": [{ "usb": { "vendorId": "303a" } }] }

```ts
import { serial } from "skathi:serial";

const boards = await serial.list();
choices.value = boards.map((p) => ({ label: `${p.name} (${p.path})`, port: p }));

// once the user picked one
await using port = await serial.open(choice.port, { baudRate: 115200 });
```

## Edge cases

- The promise rejects only when the system cannot be asked at all, as on Linux without sysfs at `/sys`.
- `NotSupportedError`: the host was built without the `serial` feature.

## Related

- [SerialPortInfo](serial-port-info.md)
- [serial.onconnect](serial-events.md)
- [serial.open()](serial-open.md)

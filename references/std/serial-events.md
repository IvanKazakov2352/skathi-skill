# serial.onconnect

> `connect` and `disconnect` on the `serial` object, as a port sk.config.json allows comes and goes.

Source: https://skathi.land/std/serial-events/

- Kind: Object (skathi:serial)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/serial/watch.rs)

## Syntax

```ts
import { serial } from "skathi:serial";

serial.onconnect: ((event: SerialPortEvent) => void) | null
serial.ondisconnect: ((event: SerialPortEvent) => void) | null
serial.addEventListener(type: "connect" | "disconnect", listener: (event: SerialPortEvent) => void): void

interface SerialPortEvent extends Event {
  readonly port: SerialPortInfo
}
```

## Behavior

- An event fires only for a port `serial.list()` would show: one a rule allows by its path, an alias or its USB device. A port a rule allows only by an alias or its device connects once the system has made the link or reported the device, which can be a moment after the port itself appears.
- `event.port` is a [`SerialPortInfo`](serial-port-info.md), and `serial.open(event.port, …)` opens it. A `disconnect` carries what its `connect` did, so a port that went can still be told by its USB serial number. `event.target` and `event.currentTarget` are `serial`; `this` in a listener is not, so use `event.target` or an arrow function.
- The system is watched from the first listener or handler to the last; `once` and `signal` take a listener away as they do on any `EventTarget`. A reload of the page removes the page's listeners and handlers and what it set on `serial`, and the watch stops with them.
- On Linux the watch hears udev, so when `connect` fires the port is ready: its permissions are set and its `/dev/serial/by-id` links made. It also watches `/dev`, which is what it hears where uevents do not arrive, as in a Flatpak or a container. On macOS it takes IOKit's notices, on Windows those of COM port and modem interfaces and changes to `HARDWARE\DEVICEMAP\SERIALCOMM`.
- A port whose path now leads to another device fires `disconnect` for the old one and `connect` for the new one.
- `disconnect` on the module is about the system's ports. An open [`SerialPort`](serial-port.md) fires its own `disconnect` when its device goes.

## Examples

### Reopen a board when it is plugged back in

sk.config.json: "permissions": { "serial": [{ "usb": { "vendorId": "1209", "productId": "0001", "serialNumber": "SKPROBE01" } }] }

```ts
import { serial, type SerialPort, type SerialPortInfo } from "skathi:serial";

let port: SerialPort | null = null;

async function attach(info: SerialPortInfo) {
  port = await serial.open(info, { baudRate: 115200 });
  port.ondisconnect = () => (port = null);
}

serial.onconnect = (e) => attach(e.port);
const [present] = await serial.list();
if (present) await attach(present);
```

## Related

- [serial.list()](serial-list.md)
- [SerialPortInfo](serial-port-info.md)
- [SerialPort](serial-port.md)

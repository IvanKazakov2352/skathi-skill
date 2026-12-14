# Rs485Options

> What the driver does with RTS around each transmission on a half-duplex RS-485 bus.

Source: https://skathi.land/std/serial-rs485-options/

- Kind: Type (skathi:serial)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { Rs485Options } from "skathi:serial";

export interface Rs485Options {
    /** RTS high while sending, low otherwise; `false` the other way round. Default `true`. */
    rtsOnSend?: boolean;
    /** Milliseconds from raising RTS to the first bit, a whole number from 0 to 100. Default 0. */
    delayBeforeSend?: number | TimeSpan;
    /** Milliseconds from the last bit to dropping RTS, a whole number from 0 to 100. Default 0. */
    delayAfterSend?: number | TimeSpan;
    /** Hear our own transmission. Default `false`. */
    receiveOwn?: boolean;
    /** Switch on the port's built-in bus terminator, where it has one. Default `false`. */
    termination?: boolean;
}
```

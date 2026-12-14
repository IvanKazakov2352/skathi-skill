# Angle

> An angle that reads in degrees and radians and normalizes to one turn.

Source: https://skathi.land/std/angle/

- Kind: Class (skathi:units)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/units.rs)

## Syntax

```ts
import { Angle } from "skathi:units";

export interface Angle {
    readonly degrees: number;
    readonly radians: number;
    /** The same direction from 0° up to, not including, 360°. */
    normalize(): Angle;
    /** `"90°"`. */
    toString(): string;
}
Angle.deg(value: number): Angle
Angle.rad(value: number): Angle
```

## Behavior

- An angle is made by `Angle.deg()` or `Angle.rad()`; the type has no public constructor. An angle is immutable.
- `normalize()` returns a new angle with the same direction, from 0° up to, not including, 360°.
- `toString()` writes the degrees with up to three decimals and the degree sign: `"90°"`. The text does not depend on the locale.
- An `Angle` has no `valueOf()`. Compare `degrees` or `radians`.

## Examples

### Convert and normalize

```ts
import { Angle } from "skathi:units";

Angle.rad(Math.PI).degrees; // 180
Angle.deg(180).radians === Math.PI; // true
Angle.deg(-90).normalize().degrees; // 270
String(Angle.deg(450).normalize()); // "90°"
```

### Turn a dial by the pointer position

```ts
import { Angle } from "skathi:units";

export function dialAngle(dial: HTMLElement, event: PointerEvent): Angle {
  const box = dial.getBoundingClientRect();
  const x = event.clientX - (box.left + box.width / 2);
  const y = event.clientY - (box.top + box.height / 2);
  return Angle.rad(Math.atan2(y, x)).normalize();
}

export function rotate(dial: HTMLElement, angle: Angle): void {
  dial.style.transform = "rotate(" + angle.degrees + "deg)";
}
```

## Edge cases

- `Angle.deg()` and `Angle.rad()` throw a `RangeError` when the value is not a finite number.

## Related

- [Frequency](frequency.md)
- [DataSize](data-size.md)

# StructWriter

> Writes the fields of a struct, or of an array of structs, into a buffer at the right offsets.

Source: https://skathi.land/std/struct-writer/

- Kind: Class (skathi:gpu)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.

## Syntax

```ts
import { struct } from "skathi:gpu";

readonly writer.buffer: ArrayBuffer
readonly writer.byteOffset: number
readonly writer.byteLength: number
readonly writer.count: number
readonly writer.elements: number

writer.set(field: string, value: FieldValue): this
writer.setAll(values: { [field: string]: FieldValue }): this
writer.at(index: number): this
writer.view(field: string, index?: number): StructWriter
writer.clear(): this
```

## Behavior

- A writer comes from a struct's `writer()`. `buffer`, `byteOffset` and `byteLength` are what `queue.writeBuffer()` takes.
- `set()` takes a number for a scalar. For a vector it takes the numbers in order, as an array or a typed array, or an object with `x`, `y`, `z` and `w`.
- A matrix takes its numbers column by column. Nine numbers for a `mat3x3f` are spread over its three padded columns; twelve are taken as the buffer holds them.
- An array of scalars, vectors or matrices takes one flat run of numbers, and the writer puts each element at its stride. A field that is a struct takes an object by field name, and an array of structs an array of such objects. Fields left out keep their bytes.
- A `u32` or `i32` field throws a `RangeError` for a number that is not a whole number in its range, instead of wrapping it.
- A normalized field takes the floats the shader will see, like a vector. Each is clamped to 0..1 (`unorm`) or -1..1 (`snorm`) and rounded to the nearest step, halves away from zero: `0.5` is stored as 128 in a `unorm8x4`. `NaN` throws a `RangeError`.
- `at(index)` moves the writer to another struct of the buffer; the calls after it write there.
- `view(field, index)` gives a writer over a struct inside this one, in the same buffer: the struct in `field`, or element `index` of an array of structs. Use it where one element changes each frame.
- `clear()` zeroes every struct of the writer.
- The writer is JavaScript, not a host call: a `set()` is a store or two into typed arrays, which the JIT inlines.

## Examples

### Many structs in one buffer

```ts
import { struct, wgsl } from "skathi:gpu";

const Particle = struct(
  "Particle",
  { position: wgsl.vec2(wgsl.f32), velocity: wgsl.vec2(wgsl.f32), life: wgsl.f32 },
  { layout: "storage" },
);

const COUNT = 1024;
const particles = Particle.writer(undefined, { count: COUNT });

for (let i = 0; i < COUNT; i++) {
  particles.at(i).set("position", [Math.random(), Math.random()]).set("life", 1);
}

particles.byteLength; // 24576: 1024 of 24 bytes
```

### Nested structs and a matrix

```ts
import { struct, wgsl } from "skathi:gpu";

const Light = struct("Light", { position: wgsl.vec3(wgsl.f32), power: wgsl.f32 });
const Scene = struct("Scene", { normal: wgsl.mat3x3f, lights: wgsl.array(Light, 2) });

const scene = Scene.writer();
scene.setAll({
  normal: [1, 0, 0, 0, 1, 0, 0, 0, 1],
  lights: [{ position: [0, 4, 0], power: 10 }, { power: 2 }],
});

// One element, without touching the others.
scene.view("lights", 1).set("position", { x: 3, y: 1, z: 0 });
```

## Related

- [Struct](struct-class.md)
- [struct()](struct.md)
- [wgsl](wgsl.md)

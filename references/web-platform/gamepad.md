# Gamepad

> Reads controller buttons and axes, reports connections and plays supported rumble effects.

Source: https://skathi.land/web-platform/gamepad/

- Kind: API (System integration)
- Status in Skathi: Partial since 0.10.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/getGamepads

## Syntax

```ts
interface Gamepad {
    readonly id: string;
    readonly index: number;
    readonly connected: boolean;
    readonly timestamp: number;
    readonly mapping: "" | "standard";
    readonly axes: readonly number[];
    readonly buttons: readonly GamepadButton[];
    readonly touches: readonly never[];
    readonly vibrationActuator: GamepadHapticActuator;
}
```

## Examples

### Poll controllers and listen for connections

```ts
const pads = navigator.getGamepads?.() ?? [];
window.addEventListener("gamepadconnected", event => console.log(event.gamepad?.id));
```

## Edge cases

- The default host includes the `gamepad` Cargo feature. A focused app exposes controllers after a deliberate controller input. Poll in a frame callback and skip null slots after disconnection.
- Mapped gamepads expose the standard button and axis order. An unmapped device reports an empty mapping. Haptic effects depend on the controller and OS backend. The current backend exposes no touch contacts or trigger-rumble effects.
- For physical button names, connection IDs, input events and SkKbd legends, use [skathi:gamepad](../std/gamepads.md).

## Types

### GamepadButton

```ts
interface GamepadButton {
    readonly value: number;
    readonly pressed: boolean;
    readonly touched: boolean;
}
```

### GamepadHapticActuator

```ts
interface GamepadHapticActuator {
    readonly type: "dual-rumble";
    readonly effects: readonly GamepadHapticEffectType[];
    playEffect(type: GamepadHapticEffectType, parameters?: GamepadEffectParameters): Promise<GamepadHapticsResult>;
    reset(): Promise<GamepadHapticsResult>;
}
```

# GamepadEvent

Source: https://skathi.land/web-platform/interface-gamepad-event/

- Kind: Interface (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/gamepad/web/objects.rs)

## Syntax

```ts
interface GamepadEvent extends Event {
    readonly gamepad: Gamepad | null;
}
new GamepadEvent(type: string, init?: GamepadEventInit): GamepadEvent
```

## Types

### GamepadEventInit

```ts
interface GamepadEventInit extends EventInit {
    gamepad?: Gamepad | null;
}
```

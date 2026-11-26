# Steps

> CSS `steps(count, position)`: `count` equal steps from 0 to 1.

Source: https://skathi.land/shaders/steps/

- Kind: Struct (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Steps(int count, StepPosition position = StepPosition.JumpEnd);
float at(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `count` | `int` | Steps, at least 1 (2 for `JumpNone`). |
| `position` (optional) | `StepPosition` | Where the jumps are. Default: `JumpEnd`. |

## Behavior

- CSS Easing Level 2: 0 before 0, 1 from 1 on, and at a step boundary the higher value. The before flag (an animation's delay phase) is taken as unset.

## Related

- [StepPosition](step-position.md)

# Steps

> CSS `steps(count, position)`: 0 before 0, 1 from 1 on, `count` equal intervals between whose values `position` picks. The before flag is taken as unset.

Source: https://skathi.land/shaders/steps/

- Kind: Struct (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

struct Steps : IEasing
{
    int count;
    StepPosition position;
    __init(int count, StepPosition position = StepPosition.JumpEnd);
    float at(float t);
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `count` | `int` | Steps, at least 1 (2 for `JumpNone`). |
| `position` (optional) | `StepPosition` | Where the jumps are. Default: `JumpEnd`. |

## Behavior

- CSS Easing Level 2: 0 before 0, 1 from 1 on, and at a step boundary the higher value. The before flag (an animation's delay phase) is taken as unset.

## Related

- [StepPosition](step-position.md)

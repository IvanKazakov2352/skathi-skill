# StepPosition

> The `<step-position>` of CSS `steps()`. `Start` and `End` are `JumpStart` and `JumpEnd`.

Source: https://skathi.land/shaders/step-position/

- Kind: Enum (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

enum StepPosition { JumpStart, JumpEnd, JumpNone, JumpBoth, Start = 0, End = 1, }
```

## Related

- [Steps](steps.md)

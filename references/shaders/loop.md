# loop

> 0..1 through each `period`, restarting: a sawtooth, 0 at whole periods.

Source: https://skathi.land/shaders/loop/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

float loop(float time, float period);
```

## Behavior

- Precision follows `time`: after about 1000 s a float carries 6e-5 s, still far below a frame.

## Related

- [pingPong](ping-pong.md)
- [floorMod](floor-mod.md)

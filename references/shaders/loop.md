# loop

> 0..1 through each `period` seconds, restarting: a sawtooth.

Source: https://skathi.land/shaders/loop/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float loop(float time, float period);
```

## Behavior

- Precision follows `time`: after about 1000 s a float carries 6e-5 s, still far below a frame.

## Related

- [pingPong](ping-pong.md)
- [floorMod](floor-mod.md)

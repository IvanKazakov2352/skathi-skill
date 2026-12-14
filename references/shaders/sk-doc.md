# [SkDoc]

> One line of author-facing documentation, echoed in CSS advisories.

Source: https://skathi.land/shaders/sk-doc/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkDoc(string text)]
```

## Examples

### Usage

```slang
[SkDoc("Ripples the backdrop")]
struct MyEffect : IEffect { ... };
```

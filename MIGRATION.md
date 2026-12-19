# Upgrade from 0.13 to 0.14.0 · 19 December 2026

[Release announcement](https://skathi.land/blog/skathi-0-14/) · [Local reference delta](CHANGES.md) · [Task tests](WORKFLOWS.md)

## Before editing

Capture runtime, CLI, build tool, host, edition, OS, enabled features and lockfile. Reproduce the current workflow on disposable data. Keep the old binary and matching payload together. Do not overwrite local edits. Dependency downloads are not offline lookups.

## Align versions only on an explicit upgrade

For the [Bun setup](references/quick-start.md), from the project directory:

```sh
bun add @skathi-native/runtime@^0.14.0
bun add -d @skathi-native/cli@^0.14.0
bunx sk check
bunx sk build
```

Use the existing project scripts where applicable. Align a Rust host's `skathi` crate or [.NET host](references/embedding/dotnet.md) `Skathi.Hosting` with 0.14.0, preserving selected features. Regenerate declarations as needed. For direct gpui dependencies remove `webgl`, `webgpu`, `gles`; `runtime-shaders` is a no-op. This does not mean WebGPU canvas is removed from application code.

## Regression gates

1. Rebuild the payload. A 0.13 payload on the 0.14 host loses application effects. Compare a release frame with the expected effects, not only a dev window. Check shipped Vite assets and package exports.
2. Verify Wayland and a working Vulkan driver for Linux desktop; Mesa lavapipe is a software option. Test on the actual deployment environment.
3. Revisit [cascade layers](references/css/at-layer.md) and unlayered overrides. Compare actual appearance in both themes and at narrow width. [Tailwind 4](references/css/feature-tailwind-4.md) remains partial. Do not assume subgrid, columns, float, blend modes or 3D transforms. Tailwind 3 projects can retain their config.
4. [Forms](references/elements/form-controls.md) block invalid submission. Test keyboard submit, focus, cancellation and corrected resubmission. Use `novalidate` only for intentional independent validation.
5. [Lottie](references/elements/lottie.md) expressions share an 8 ms budget per animation at load and a fresh 8 ms per frame. Handle `error`, simplify costly expressions or bake keyframes.
6. Review new checks [SK0008](references/sk-check/sk0008.md), [SK6015](references/sk-check/sk6015.md) and [SK6016](references/sk-check/sk6016.md). SK4007 was retired. Re-run type checks, project tests and one packaged workflow outside the checkout. If rolling back, restore matching manifests, lockfile, host and payload together; protect user data separately.

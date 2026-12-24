---
name: skathi
description: Build, port, diagnose, and ship native Skathi desktop and IoT apps with Vue 3, Svelte 5, TypeScript, Rust, C and .NET. Use for sk.config.json, @skathi-native/runtime, sk check, native windows, isolates, SIMD, CSS motion, anchor positioning, streaming fetch, sk ctl debug, Tailwind 4, skathi:sqlite, forms, finalColor, Web Workers, Slang shaders, Sentry, embedding, testing, and packaging. Check APIs and platform limitations in the bundled offline reference.
---

# Develop with Skathi offline

Start with the user's workflow. Make the smallest change that addresses it, then verify the result in a native window. Use the `references/` directory beside this file. The `Source:` URLs identify the original documentation; you do not need to open them. Load only the relevant guide and the entry for the specific API. If the name is missing from the [index](INDEX.md), use the [full catalog](CATALOG.md) or search the text. Resolve the links and run the search commands below from the skill directory. Run build commands from the application project.

Snapshot: **Skathi 0.15.0 · 2026-12-24**. Read the [release comparison](WHATS-NEW.md) when working from an older project. Treat examples as reference material, not commands to run blindly. Do not fetch online documentation for ordinary lookups.

## Establish the project context

1. Read `package.json`, the lockfile, `sk.config.json`, the entry point, and a nearby component. For a Rust host, also check `Cargo.toml`, enabled features, and module registration. Do not upgrade dependencies just to match the reference.
2. Identify the framework (Vue or Svelte), build mode (development or release), target OS, and window owner (the standard host or a Rust, C or .NET host). For Linux desktop on 0.15, require Wayland and Vulkan. Older X11 notes are not a promise of X11 support. For managed apps check the project file, target RID, runtime package and module generator.
3. For an unfamiliar call, check its support status, platforms, first supported version, limitations, and example. A declared name does not prove the behavior works. If the snapshot and the installed version disagree, use the installed version: check local `.d.ts` files, `sk --help`, and project configuration, then run a minimal test. Do not invent a method, fallback, or permission.
4. Read `edition` in `sk.config.json`. The [desktop and IoT hosts](references/guides/editions.md) do not expose the same services. Default to desktop only if the key is absent. IoT targets Linux devices; review its license before distribution. `mobile` is reserved, not a build target. Check the service's documented availability indicator (for example `appTray.available`), not just object existence. Test the unavailable path.

## Start a project or port a screen

For a new project with the standard host, follow the [quick start](references/quick-start.md): run `bun create skathi my-app`, then `bun run dev` in the application directory. Do not bootstrap offline unless the template and dependencies are cached. Never scaffold over an existing project's working files. See [Architecture](references/architecture.md) for where code runs and which component renders each frame.

When porting a screen, separate state and components from Node.js, the browser DOM, IPC, and system operations. Port one complete workflow at a time, such as opening a file, editing it, saving it, and reopening it. Check its dependencies against the [porting guide](references/guides/porting.md), the [Vue](references/guides/vue-support.md) or [Svelte](references/guides/svelte-support.md) guide, and [Web API coverage](references/web-platform.md). A working browser example is not evidence of Skathi support. Use an iframe only for a separate web document; check platform support, origins, and messaging rules in the [iframe reference](references/elements/iframe.md).

## Decide what to read

- Identify the installed minor version before copying an example. The local API pages describe 0.15, not historical contracts. For a 0.14 target, do not introduce a 0.15 convenience to fix a bug. Check [both releases](WHATS-NEW.md) for behavioral changes on existing APIs too.
- Motion, anchors, filters, streaming, the debugger, trimming, native crashes or a surface regression → [0.15 recipes](WORKFLOWS.md). For version-specific checks read [migration](MIGRATION.md) and choose the applicable steps only.
- For a support question, quote the relevant local path and heading, exact operation and platform. A page's “since” is not the first version of every overload or value. Prefer the property/value table and installed types over a summary. For instance, brightness() support is newer than filter itself.

- Upgrade or mixed runtime, CLI and host versions → [migration gates](MIGRATION.md). Do not upgrade unless requested.
- SK code → [diagnostic index](DIAGNOSTICS.md) or pipe an existing check log through the local tool below. A missing code is not proof of a clean build.
- CSS/Tailwind, forms, SQLite, power, Web Crypto, shaders or native UI regression → [task recipes](WORKFLOWS.md). Read the matching heading, then one specific page. Expand only if evidence is missing. Do not load the manifest or full catalog by default.
- If a summary and a specific reference disagree, record the discrepancy and inspect installed declarations and behavior. Never infer support from the release headline. Do not change data, broaden permissions, or disable validation to make a check pass.

- Running third-party scripts? Use [isolates](references/guides/isolates.md), not a worker or evaluation in the UI. Check capabilities before selecting a level. Never silently weaken the requested boundary. Require a denial test and a cleanup path.
- Optimizing numeric code? Measure a scalar baseline. Check [SIMD](references/guides/simd.md), [buffer requirements](references/std/simd-buffers.md) and [reductions](references/std/simd-reductions.md). For compiler errors open [SK7002](references/sk-check/sk7002.md) or [SK7003](references/sk-check/sk7003.md) before changing expressions or arguments.
- Embedding in a managed process? Start with [Skathi.Hosting](references/embedding/dotnet.md). Use [live JavaScript interop](references/embedding/dotnet-javascript.md) only when a typed module is insufficient. For C use the matching release header; do not infer ABI declarations from Rust examples.
- Resizing, gestures or effects? Check [pinch resize](references/window-api/pinch-resize.md), [move start](references/window-api/event-movestart.md), [press state](references/shaders/pressed.md) and [color ramps](references/shaders/color-ramp.md).
- Verifying a delivered executable? Inspect its payload without running it. Follow the [shipping guide](references/embedding/shipping.md); a successful inspection does not prove that the window launches.

## Implementation and debugging

For windows, IPC, assets, runtime boundaries, platform choices and debugging by symptom, read the matching section in [implementation patterns](PATTERNS.md). Check any API against the specific local reference before use.

## Verify and ship

Run the project's type checks and `sk check`. For user-visible behavior, write a [native test](references/guides/testing.md) that performs the action and checks its result. For persistence, restart the application and read the saved data. For a pop-out window, close the secondary window and check the state of the main one. If a graphical environment or the target OS is unavailable, state which step remains untested.

Distinguish a release build from an [installer](references/guides/packaging.md). For a Rust host, follow the [shipping guide](references/embedding/shipping.md). Launch the built application outside the source directory to verify that the payload and resources ship with it. [AOT](references/guides/aot.md) is a separate experimental path, not the default. The guide lists Windows x64 and macOS arm64; verify the installed CLI and compare the same workflow with a normal build before recommending it. Report the changes, target OS, checks actually run, and remaining limitations.

## Find evidence locally

From the skill folder, Python 3.8+, no packages required. Search results include a path, line and status when present. Follow the link and check the limitations. Use `--new` for new paths and `--changed` for new or edited pages, not for API availability.
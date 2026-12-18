---
name: skathi
description: Build, port, diagnose, and ship native Skathi desktop and IoT apps with Vue 3, Svelte 5, TypeScript, Rust, C and .NET. Use for sk.config.json, @skathi-native/runtime, sk check, native windows, isolates, SIMD, Web Workers, Slang shaders, Sentry, embedding, testing, and packaging. Check APIs and platform limitations in the bundled offline reference.
---

# Develop with Skathi offline

Start with the user's workflow. Make the smallest change that addresses it, then verify the result in a native window. Use the `references/` directory beside this file. The `Source:` URLs identify the original documentation; you do not need to open them. Load only the relevant guide and the entry for the specific API. If the name is missing from the [index](INDEX.md), use the [full catalog](CATALOG.md) or search the text. Resolve the links and run the search commands below from the skill directory. Run build commands from the application project.

Snapshot: **Skathi 0.13.0 · 2026-12-18**. Read the [update notes](CHANGES.md) when working from an older project. Treat examples as reference material, not commands to run blindly. Do not fetch online documentation for ordinary lookups.

## Establish the project context

1. Read `package.json`, the lockfile, `sk.config.json`, the entry point, and a nearby component. For a Rust host, also check `Cargo.toml`, enabled features, and module registration. Do not upgrade dependencies just to match the reference.
2. Identify the framework (Vue or Svelte), build mode (development or release), target OS, and window owner (the standard host or a Rust, C or .NET host). For Linux desktop on 0.13, require Wayland. Older X11 notes are not a promise of X11 support. For managed apps check the project file, target RID, runtime package and module generator.
3. For an unfamiliar call, check its support status, platforms, first supported version, limitations, and example. A declared name does not prove the behavior works. If the snapshot and the installed version disagree, use the installed version: check local `.d.ts` files, `sk --help`, and project configuration, then run a minimal test. Do not invent a method, fallback, or permission.
4. Read `edition` in `sk.config.json`. The [desktop and IoT hosts](references/guides/editions.md) do not expose the same services. Default to desktop only if the key is absent. IoT targets Linux devices; review its license before distribution. `mobile` is reserved, not a build target. Check the service's documented availability indicator (for example `appTray.available`), not just object existence. Test the unavailable path.

## Start a project or port a screen

For a new project with the standard host, follow the [quick start](references/quick-start.md): run `bun create skathi my-app`, then `bun run dev` in the application directory. Do not bootstrap offline unless the template and dependencies are cached. Never scaffold over an existing project's working files. See [Architecture](references/architecture.md) for where code runs and which component renders each frame.

When porting a screen, separate state and components from Node.js, the browser DOM, IPC, and system operations. Port one complete workflow at a time, such as opening a file, editing it, saving it, and reopening it. Check its dependencies against the [porting guide](references/guides/porting.md), the [Vue](references/guides/vue-support.md) or [Svelte](references/guides/svelte-support.md) guide, and [Web API coverage](references/web-platform.md). A working browser example is not evidence of Skathi support. Use an iframe only for a separate web document; check platform support, origins, and messaging rules in the [iframe reference](references/elements/iframe.md).

## Route 0.13 tasks

- Running third-party scripts? Use [isolates](references/guides/isolates.md), not a worker or evaluation in the UI. Check capabilities before selecting a level. Never silently weaken the requested boundary. Require a denial test and a cleanup path.
- Optimizing numeric code? Measure a scalar baseline. Check [SIMD](references/guides/simd.md), [buffer requirements](references/std/simd-buffers.md) and [reductions](references/std/simd-reductions.md). For compiler errors open [SK7002](references/sk-check/sk7002.md) or [SK7003](references/sk-check/sk7003.md) before changing expressions or arguments.
- Embedding in a managed process? Start with [Skathi.Hosting](references/embedding/dotnet.md). Use [live JavaScript interop](references/embedding/dotnet-javascript.md) only when a typed module is insufficient. For C use the matching release header; do not infer ABI declarations from Rust examples.
- Resizing, gestures or effects? Check [pinch resize](references/window-api/pinch-resize.md), [move start](references/window-api/event-movestart.md), [press state](references/shaders/pressed.md) and [color ramps](references/shaders/color-ramp.md).
- Verifying a delivered executable? Inspect its payload without running it. Follow the [shipping guide](references/embedding/shipping.md); a successful inspection does not prove that the window launches.

## Choose an implementation

| Task | Implementation and checks |
|---|---|
| Windows, tray, and exit | Distinguish [startup configuration](references/sk-config.md) from actions on an [open window](references/window-api.md). For a palette that shares application state, see [pop-out windows](references/guides/pop-out-windows.md). For a background app, distinguish closing the window, hiding it, and exiting the process in the [background operation guide](references/guides/closing-and-background.md). Check how the user restores a hidden window. |
| Layout, input, and forms | Choose a [native element](references/elements/overview.md). Use `input` or `textarea` for plain text and [sk-editor](references/elements/sk-editor.md) for rich text. Check the [CSS property](references/css.md) and the specific value you need. Test focus, keyboard input, and input method editors (IMEs) where relevant. |
| Images, video, and effects | Choose `img`, `video`, `canvas`, `sk-surface`, or `sk-layer` based on where frames originate and who owns them. For GPU sharing, read the guide for the actual backend. Check the [shader contract and color space](references/shaders.md); plan for [lower quality settings](references/guides/adaptive-effects.md) for expensive effects. |
| Platform features | Start with the [App APIs](references/app-api.md) and [Skathi modules](references/std.md), then check the required permissions in the configuration. If the app launches an external program, allow only the command and arguments it needs. Do not broaden access to work around a configuration error. |
| Custom Rust functionality | Check registration and `native:<name>` imports in [Native modules](references/embedding/native-modules.md). Keep blocking work off the UI thread; see [Errors and tasks](references/embedding/native-modules/errors-and-tasks.md). For events, account for both subscription and initial state. Generate declarations from the actual executable as described in [Types and testing](references/embedding/native-modules/types-and-testing.md). |

## Match the implementation to the runtime

- **CPU-heavy TypeScript:** Profile first. A [Worker](references/guides/workers.md) is experimental and has its own VM. Do not wrap already asynchronous host APIs just to make them asynchronous. For heavy JS, start a dedicated module with `new Worker(new URL("./job.worker.ts", import.meta.url), { type: "module" })`. Keep UI state in the page, define a typed message contract, discard stale replies, handle errors, and terminate the worker when no longer needed. Test buffer ownership after transfer. Check the guide's AOT section before publishing.
- **Keyboard and menus:** Use the [shortcut recipe](references/guides/recipes/keyboard-shortcuts.md) to distinguish global shortcuts from in-app bindings. Show the same binding with [SkKbd](references/elements/sk-kbd.md); verify a layout switch and the platform modifier. For [SkContextMenu](references/elements/sk-context-menu.md), exercise submenus, Escape, focus return, and placement at a window edge.
- **GPU code:** Separate CSS effects from [WebGPU shaders in Slang](references/guides/gpu-shaders.md). For the latter, check the imported descriptor, named bindings and device against [loadShader](references/std/load-shader.md). Test the published build on the target backend. For native frames, pick [surface](references/embedding/native-frames.md) when Skathi composites the frame or [layer](references/embedding/native-layer.md) when the host presents it.
- **Reporting failures:** Do not enable telemetry by default. When requested, use the [Skathi Sentry integration](references/guides/sentry.md), obtain consent, redact sensitive fields, keep upload tokens out of the app, and match source maps to the release. Test consent refusal as well as approved reporting.
- **Desktop workflows:** For launch files, deep links, and saving, use [files and links](references/guides/recipes/files-and-links.md). For theme, offline status, badges, and application metadata, use [app and system](references/guides/recipes/app-and-system.md). Test a cold launch, a repeated action while running, and cancellation where applicable.

## Diagnose the symptom

- **A style has no effect:** Open the F12 inspector. Inspect the [element tree and styles](references/devtools/elements.md), check whether the selector matches, identify the winning declaration, then consult the property entry. Do not change the state model before isolating the cause.
- **Frames are slow:** Reproduce one interaction and record a [performance profile](references/devtools/performance.md). Distinguish forced layout and unnecessary repaints from the cost of drawing. Fix one cause at a time and repeat the same interaction. For memory issues, use the [memory guide](references/guides/memory.md).
- **`sk check` reports a diagnostic:** Find the exact code in the [diagnostics catalog](references/sk-check.md) and compare its example with the project code. Open `references/sk-check/<lowercase-code>.md` for an active code; consult the retired list for older versions. Do not disable warnings globally for one call.
- **A problem appears only in the Rust host:** Follow [Embedding troubleshooting](references/embedding/troubleshooting.md). Check the payload build, payload location, enabled features, and host version separately. Use the [network and storage inspector](references/devtools/network-and-storage.md) for requests and persisted state.

## Verify and ship

Run the project's type checks and `sk check`. For user-visible behavior, write a [native test](references/guides/testing.md) that performs the action and checks its result. For persistence, restart the application and read the saved data. For a pop-out window, close the secondary window and check the state of the main one. If a graphical environment or the target OS is unavailable, state which step remains untested.

Distinguish a release build from an [installer](references/guides/packaging.md). For a Rust host, follow the [shipping guide](references/embedding/shipping.md). Launch the built application outside the source directory to verify that the payload and resources ship with it. [AOT](references/guides/aot.md) is a separate experimental path, not the default. The guide lists Windows x64 and macOS arm64; verify the installed CLI and compare the same workflow with a normal build before recommending it. Report the changes, target OS, checks actually run, and remaining limitations.

## Search locally

For ranked literal matches use `python scripts/search.py "Simd.kernelF32"` (Python 3.8+). Open `INDEX.md` directly; no search tool is required. If ripgrep is installed, run these commands from the skill directory:

```sh
rg -in -F 'appWindow.restore' references/window-api
rg -il -F 'AudioWorkletProcessor' references
```

In PowerShell without ripgrep:

```powershell
Get-ChildItem references -Recurse -Filter *.md | Select-String -SimpleMatch 'AudioWorkletProcessor'
```

Read the specific reference entry first, then the lifecycle guide or integration example. None of these steps requires access to the website.

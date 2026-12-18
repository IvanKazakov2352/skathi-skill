# Skathi 0.13.0 | Topic index

[Agent instructions](SKILL.md) · [0.13 workflows](WORKFLOWS.md) · [All 1,840 pages](CATALOG.md) · [Changes](CHANGES.md)

## Getting started

- [Vue, naturally native.](references/introduction.md): Build native desktop apps with Vue or Svelte and TypeScript, without Electron or a webview. A GPU renderer, JavaScriptCore, and the components you already know.
- [Skathi vs Electron vs Tauri](references/comparison.md): Skathi vs Electron vs Tauri 2. App size, memory, processes, start time and the cost of a native call, measured with the same app on one machine.
- [Your first native app](references/quick-start.md): Create a Vue or Svelte application with Bun and run it in the native desktop host.
- [The runtime model](references/concepts.md): How Vue components, the native element tree, JavaScriptCore, and Rust platform services fit together.
- [Architecture](references/architecture.md): How a Skathi app is put together: what the build makes, what runs on the UI thread and what runs beside it, where JavaScript ends and Rust begins, and the path of one frame from a click to the GPU.

## Guides

- [Recipes](references/guides/recipes.md): Short, complete answers to things a desktop app does: open the files it was started with, handle a deep link, show the window on a global shortcut, badge the icon, remember the theme, open and save a file, react to going offline, fill an About box, open a link in the browser.
- [Files and links](references/guides/recipes/files-and-links.md): Recipes for files and links: open the files the app was started with, handle a deep link, open and save a text file, open a link in the browser.
- [Keyboard shortcuts](references/guides/recipes/keyboard-shortcuts.md): Recipes for shortcuts: show the window on a global shortcut, and bind and display a shortcut with keymaps and SkKbd, from keys to mouse and gamepad buttons.
- [App and system](references/guides/recipes/app-and-system.md): Recipes for the app's place in the system: badge the icon with an unread count, remember the theme, react to going offline, fill an About box.
- [Windows](references/guides/windows.md): The main window from launch to quit, how to configure it, change its state, react to it and remember it, on Windows, macOS and Linux.
- [Custom title bars](references/guides/custom-title-bar.md): Draw your own title bar with drag regions, caption buttons and edge resizing, and know what each OS does with it.
- [Pop-out windows](references/guides/pop-out-windows.md): Open part of your component tree in its own OS window with SkWindow, for palettes, inspectors, tooltips and click-through overlays.
- [Closing, hiding and quitting](references/guides/closing-and-background.md): Ask before closing, keep running in the background, bring the window back, and save data when the app quits.
- [Text rendering](references/guides/text-rendering.md): The CSS that makes text in a Skathi app look like text in a native one, with a preset for the root of your app, what each line of it changes on each platform, and when to leave a line out.
- [Adaptive effects](references/guides/adaptive-effects.md): Use CPU pressure and the active power profile to reduce shader detail or disable expensive effects.
- [Writing effects with the shader library](references/guides/shader-library.md): Import Skathi's Slang modules into an effect, work with colours whose encoding is in the type, and mix, lighten and check contrast the way CSS and colord do.
- [Writing window.gpu shaders in Slang](references/guides/gpu-shaders.md): Write WebGPU shaders in Slang, import them from TypeScript, bind groups and buffers by name, and ship them as precompiled blobs that run without a WGSL compile.
- [Drawing with a pen](references/guides/pen-input.md): Read pressure, tilt, the eraser and the barrel button from a stylus with ordinary Pointer Events, and draw every reading of a stroke.
- [Audio worklets](references/guides/audio-worklets.md) (Experimental): Run your own DSP inside a Web Audio graph. AudioWorkletProcessor in JavaScript on the worklet's own thread, or a processor written in Rust that runs in the audio callback.
- [Drop files into a window](references/guides/file-drop.md): Accept files from a desktop file manager, preview large videos, read dropped directories and pass paths to native code.
- [Performance advisories](references/guides/performance-advisories.md): The warnings a development build prints when a component does work that changes nothing, and how to fix each one.
- [Best practices](references/guides/best-practices.md): What to do and what to avoid so a Skathi app stays fast and behaves as you expect, from rendering cost and animation to layout reads, CSS support and platform APIs.
- [Memory use](references/guides/memory.md): Where a Skathi app's memory goes, how to read the numbers, and the settings that lower them: "memory": "low", the AOT memory profile and what the GPU driver holds.
- [Workers](references/guides/workers.md) (Experimental): Run long JavaScript work off the UI thread with Web Workers. Creating one, messages and transfer, MessageChannel, what a worker's scope has, errors, what a worker costs and how it runs in an AOT build.
- [Isolates](references/guides/isolates.md) (Experimental): Run code you did not write, or do not want near your app's objects, in a realm, a VM or a process of its own. Levels, loading code, grants for functions, files, network and storage, messages, limits and exits.
- [SIMD](references/guides/simd.md): Run arithmetic over whole typed arrays in native SIMD loops with skathi:intrinsics. When a batch beats a JavaScript loop, the Simd operations, kernels that fuse several of them into one pass, SSE, AVX and NEON by name, and what an AOT build compiles.
- [Ahead-of-time compilation](references/guides/aot.md) (Experimental): Compile JavaScript to a native image with sk publish --aot on Windows x64 or Apple Silicon. How it works, what it changes, and how to diagnose it.
- [Vue support](references/guides/vue-support.md): Which Vue 3 features work in a Skathi app, which work with limits and which do not, what to use instead, and the sk check code that reports each one.
- [Svelte support](references/guides/svelte-support.md): Which Svelte 5 features work in a Skathi app, which work with limits and which do not, what to use instead, and the sk check code that reports each one.
- [Porting from Electron or Tauri](references/guides/porting.md): What to expect when an Electron or Tauri app moves to Skathi: what replaces the main process and IPC, where each Electron and Tauri API goes, what has no counterpart yet, and an order to do the work in.
- [Testing your app](references/guides/testing.md): Drive a real Skathi window from bun test with @skathi-native/test. Launch an app, find elements, click and type, assert text, evaluate code in the app, check its logs, test a packaged build and pop-out windows, and run it all without taking over your desktop.
- [Packaging an app for installation](references/guides/packaging.md): Turn a release build into an installer for each system with sk package, configured from sk.config.json.
- [Editions](references/guides/editions.md): What a Skathi edition is, how an app picks one with "edition" in sk.config.json, what the desktop and iot editions carry, how code tells which APIs it has, the hosts of each edition and the licence of iot.
- [Reporting errors to Sentry](references/guides/sentry.md): Send your app's errors, breadcrumbs and release health to Sentry with @skathi-native/sentry. Install it, call init, report Vue and Svelte component errors, upload source maps after sk publish, and ask the user for consent.

## Elements

- [Elements](references/elements/overview.md): The elements Skathi draws or runs natively, beyond plain layout boxes, and the ones that behave differently from a browser. One line each, with a page per element.
- [<sk-surface>](references/elements/sk-surface.md): The element that shows frames native code renders, such as a video player, a game engine's viewport or another process, composited like any other element. Its attributes, events, sizing and CSS.
- [<sk-layer>](references/elements/sk-layer.md): The element that marks where the embedding program shows a native layer of its own under the page, such as a video player's swap chain or a Metal layer. Its attribute, what the page must leave transparent, and the CSS that reaches the layer.
- [<lottie>](references/elements/lottie.md): Play a Lottie (Bodymovin) animation from JSON or a .tgs file. Attributes, events, sources, how frames are rasterized off the UI thread, sizing and CSS, and what differs from lottie-web.
- [<sk-sticker>](references/elements/sk-sticker.md): Play animated stickers and emoji from Lottie (.json, .tgs) or WebM with alpha, many at once. Copies of one source share a decode, a clock and their frames. Attributes, events, caching, sizing and reduced motion.
- [<sk-editor>](references/elements/sk-editor.md): A native rich text editor for chat composers and small documents. Marks, atoms backed by real elements, line blocks, decorations, transactions, undo, IME and the clipboard, styled with ::mark(), ::line() and ::decoration().
- [SkWindow](references/elements/sk-window.md): The component that opens a second OS window painting part of your component tree, with the same state and no message passing. What it renders, its props, events and exposed values, and where the full guide is.
- [SkContextMenu](references/elements/sk-context-menu.md): The components that open a context menu or dropdown in native popups that can extend past the window's edge, with submenus and full keyboard navigation. What they render, their props and events, and where the full guide is.
- [SkKbd](references/elements/sk-kbd.md): The component that draws a keyboard shortcut, mouse button or gamepad button as keycaps, following the platform and the active keyboard layout, with one accessible name. What it renders, its props, and where the full guide is.
- [<video>](references/elements/video.md): How <video> and <audio> play through Media Foundation, AVFoundation or GStreamer, which sources and events they support, and how video frames reach the screen.
- [<img>](references/elements/img.md): How <img> resolves its source, which formats it decodes and on which thread, when load fires, how decodes are shared and shrunk to the size shown, and which attributes and CSS apply.
- [Inline <svg>](references/elements/svg.md): Inline <svg> is one leaf element whose subtree is serialized and drawn by resvg. Its two paint paths, what CSS reaches the shapes, what a reactive change costs, sizing, events and the limits against a browser.
- [<canvas>](references/elements/canvas.md): How <canvas> draws, with a 2D context rasterized on the CPU or a WebGPU context on Direct3D 12, Metal or Vulkan, how its bitmap reaches the screen, sizing and device pixels, CSS, limits and what differs from a browser.
- [<iframe>](references/elements/iframe.md): What <iframe> is in Skathi, a web document in the system webview (WebView2 on Windows, WKWebView on macOS) composited under the app. What it can load, messaging with postMessage, origins, input, sizing, the limits, and how the platforms differ.
- [<input> and <textarea>](references/elements/text-fields.md): How Skathi's native text editor behaves in <input> and <textarea>, which types and attributes it reads, IME on each platform, undo, the clipboard, keys, events, styling, and what a browser has that it does not.
- [Form controls](references/elements/form-controls.md): How Skathi draws checkboxes, radios, range sliders, color inputs, <select> and file inputs natively, which keys and events each has, how to style them, and how forms submit.
- [<a>](references/elements/links.md): What a link does in an app without a browser. <a href> opens web and mail links in the system, relative links do nothing, and <a download> saves blob and data URLs through a Save As dialog.

## Devtools

- [Devtools](references/devtools/overview.md): Every development build of a Skathi app carries an inspector. Open it with F12, find your way around it, and see which builds have it.
- [Elements and styles](references/devtools/elements.md): Pick an element in the app, see where it sits in the tree, which CSS rules matched it and which of their declarations won, and what each state resolves to.
- [Console](references/devtools/console.md): Read your app's console output, uncaught errors and advisories as they arrive, filter them, and run JavaScript in the app from the prompt.
- [Network and storage](references/devtools/network-and-storage.md): See every fetch, XMLHttpRequest and WebSocket the app made with headers, payload, response and timing, and read or edit localStorage, sessionStorage and IndexedDB.
- [Performance](references/devtools/performance.md): Watch frame times live, record an interaction and read each frame's calls, find forced layouts and wasted re-renders, and see where the process's memory goes.
- [Effects](references/devtools/effects.md): Tune a shader effect on a live element, then copy the --shading declaration into your stylesheet.
- [Scripting the app from outside](references/devtools/scripting.md): Drive a running app from the command line with sk ctl, the protocol the inspector itself uses. Read the tree, click, type, evaluate, record frames and take screenshots from scripts, tests and coding agents.
- [Turning devtools off and release builds](references/devtools/release-builds.md): Turn the devtools listener off in a build that has it, at startup or at runtime, and what a published build without devtools leaves out.

## Reference

- [CSS coverage](references/css.md): Supported CSS properties, layout, styling, and platform limitations in the native renderer.
- [Web platform coverage](references/web-platform.md): Browser-compatible APIs, native platform services, and the boundaries of the Skathi runtime.
- [Window API](references/window-api.md): Every method, property, event, component prop and startup option for Skathi's windows, with platform support and examples.
- [sk.config.json](references/sk-config.md): Every key of an app's sk.config.json, with its type, default, allowed values, platform notes and an example.
- [App APIs](references/app-api.md): The desktop APIs a browser does not have — tray, global hotkeys, haptics, storage folder, shell, permissions, screen capture, locale, launch, embedding and devtools — with platform support and examples.
- [Skathi modules](references/std.md): Find a skathi: module by what you want to do, from reading a controller to decoding an image. Each module lists its public API with signatures and usage examples.
- [Shader library](references/shaders.md): Public Slang modules for writing Skathi shaders and the signatures of built-in CSS effects.
- [sk check](references/sk-check.md): What sk check looks for and every code it reports: what the finding means, an example that triggers it and the fix. Errors that break an AOT build, code that runs slower in an image, typing, CSS the renderer does not apply, Vue and Svelte features, and permissions.

## Contributing

- [Writing documentation](references/authoring.md): Add Markdown pages, Vue examples, highlighted code, and documentation that agents can read.

## Embedding

- [Embedding Skathi in a Rust program](references/embedding/overview.md): Run a Skathi app inside your own Rust executable with the skathi crate. What embedding gives you, what it costs, how the pieces fit, and where to go next.
- [Your first embedder](references/embedding/first-embedder.md): From an empty folder to a Rust executable that runs a Skathi app. The payload, Cargo.toml, the build script, main, and what the first build downloads.
- [Run a Skathi app from .NET](references/embedding/dotnet.md): Restore the Generic Host SDK and prebuilt runtime, run the counter example, edit a typed C# module and publish a desktop app.
- [Use the live JavaScript page from C#](references/embedding/dotnet-javascript.md): Call the page's functions, expose managed classes and exchange Promises, typed arrays and ES modules from a Skathi .NET host.
- [Native modules](references/embedding/native-modules.md): The everyday way an embedded app and its Rust program talk.
- [Values and types](references/embedding/native-modules/values.md): What every Rust type is in the app and how it crosses, borrowed strings and bytes, typed arrays, the
- [Errors, tasks and threads](references/embedding/native-modules/errors-and-tasks.md): What the app sees when a native module function returns Err, panics or gets the wrong argument; how
- [Events](references/embedding/native-modules/events.md): Send news from Rust to the app with Handle::emit_to, from your own threads or from inside a native module; how delivery works, why an event nobody hears is dropped, and the state-plus-event pattern that covers it.
- [Types, tests and CI](references/embedding/native-modules/types-and-testing.md): The native-modules.d.ts your exe generates, answering sk types before your program's own startup, keeping the declarations current in CI, testing a module in Rust and in the app, and building the same code with Vite or vitest.
- [Migrating from appHost.call](references/embedding/native-modules/migrating.md): Move an embedder from Builder::function, appHost.call and Handle::emit to native modules, one function at a time, with the before and after side by side.
- [Native APIs in the setup hook](references/embedding/native-api.md): Build JS objects of your own in the engine. Builder::setup and HostContext, native namespaces backed by Rust functions, posting results from worker threads into the page, frame, reload and shutdown hooks, cookies and OS-sealed secrets.
- [Native frames: <sk-surface>](references/embedding/native-frames.md): Show what a native renderer draws (a video player such as libmpv, a game engine, another process) inside a Skathi element, with Vue or Svelte UI over and around it. The element, its events, and presenting frames from Rust.
- [GPU frames on Windows](references/embedding/gpu-frames.md): Present Direct3D 11 and Direct3D 12 textures to <sk-surface> without a CPU copy, share textures across devices, processes and Vulkan, and synchronise with keyed mutexes or fences.
- [GPU frames on macOS](references/embedding/gpu-frames-macos.md): Present Metal textures, IOSurfaces and CVPixelBuffers to <sk-surface> without a CPU copy, from Skathi's own MTLDevice, another device or process, VideoToolbox or AVFoundation, synchronised with MTLSharedEvent.
- [A native layer under the page: <sk-layer>](references/embedding/native-layer.md): Put a native layer of your own (a video player's swap chain, a Metal layer) under a Skathi element, told where the element is from the frame that paints it, and moved with it between windows.
- [Window, tray and hotkeys](references/embedding/desktop.md): Control the embedded app's window from Rust (show, hide at start, close, wait), give it a tray icon and global hotkeys from the native side, and let your exe own single instance and deep links.
- [Dev loop and devtools](references/embedding/dev-loop.md): Hot reload inside your own executable. A dev build without the prod feature, sk dev --exe, the inspector on F12, and logs.
- [Features and size](references/embedding/features.md): Every Cargo feature of the skathi crate, what the app loses with it off, and what it costs in exe size, crates and build-time downloads. With feature sets for a UI-only program, a media app and a background tool, and a CI check of what you linked.
- [Shipping an embedded app](references/embedding/shipping.md): Where the payload lives (beside the exe or inside it), the profile and storage encryption, binary size with opt-level and rust-lld, and running on macOS, where AppKit owns the main thread.
- [Troubleshooting embedding](references/embedding/troubleshooting.md): The errors an embedded Skathi reports at build time, at start and while running, what causes each, and the fix.

# sk check

> What sk check looks for and every code it reports: what the finding means, an example that triggers it and the fix. Errors that break an AOT build, code that runs slower in an image, typing, CSS the renderer does not apply, Vue and Svelte features, and permissions.

Source: https://skathi.land/sk-check/

`sk check` reads the app the way a production build does and reports what will not work, or will
work differently, before the app runs. It looks at the files the bundle includes, the app's own and
those of its dependencies: the scripts, the stylesheets, the `<style>` blocks and `style`
attributes of components, the effect shaders, and the permissions in sk.config.json.

```sh
bunx sk check                  # the app in this folder
bunx sk check apps/notes       # another one
bunx sk check --deny-warnings  # for CI: warnings fail too
bunx sk check --no-deps        # only the app's own code
bunx sk check --format json    # one JSON report on stdout
```

Every finding has a code. `SK2005` on a line of the report is a page here:
[`/sk-check/sk2005/`](sk-check/sk2005.md). The same text is in the terminal:

```sh
bunx sk explain SK2005
bunx sk explain --list
```

## When it runs

- **By hand or in CI**, as above.
- **In `sk build` and `sk publish`.** The CSS codes are printed with the build, one line each.
- **In a build with AOT.** The whole check runs first, and the build stops on its errors: an
  `SK1xxx` finding is code that throws in an image.

## Exit codes

| Exit | Meaning                                                                         |
| ---- | ------------------------------------------------------------------------------- |
| `0`  | No errors. Warnings do not fail the check unless it runs with `--deny-warnings` |
| `1`  | Errors, or warnings with `--deny-warnings`                                      |
| `2`  | The check could not run as asked: a wrong flag, a wrong configuration, no build |

## Allowing a finding

A finding that is known and accepted is hidden with
[`check.allow`](sk-config.md#check.allow) in sk.config.json. It maps a code to package names and to
globs of the app's own files:

```json title="sk.config.json"
{
  "check": {
    "allow": {
      "SK2001": ["some-package"],
      "SK3003": ["src/legacy/**"]
    }
  }
}
```

The report counts what was hidden as `suppressed`. A code that does not exist stops the check with
exit code 2, so a typo cannot allow everything. Two kinds of code cannot be allowed: the ones that
stop the check, and the errors in the app's permissions. Each code's page says which it is.

## The JSON report

`--format json` prints one object, schema `skathi.check` version 1. Each entry of `diagnostics` has
the `code`, the `severity`, the `message`, the `file` relative to the app with its `range` (lines and
characters from zero, in UTF-16 units, as an editor's protocol counts them), the `package` the file
belongs to or `null` for the app's own code, a `help` line and `related` locations. `summary` has the
counts and, under `typing`, how many of the declarations the app reaches from each package are `any`.

## SK0xxx: The check itself

the check itself.

- [SK0001](sk-check/sk0001.md) (error): a file of the bundle cannot be read
- [SK0002](sk-check/sk0002.md) (warning): a file of the bundle does not parse
- [SK0003](sk-check/sk0003.md) (error): the check configuration is invalid
- [SK0004](sk-check/sk0004.md) (error): the production build fails, so the bundle's files are unknown
- [SK0005](sk-check/sk0005.md) (error): an effect shader does not compile
- [SK0006](sk-check/sk0006.md) (warning): the shaders could not be checked
- [SK0007](sk-check/sk0007.md) (error): a window.gpu shader does not compile
- [SK0008](sk-check/sk0008.md) (warning): a Vite plugin hook has limited native support

## SK1xxx: Breaks under AOT

breaks under AOT.

- [SK1001](sk-check/sk1001.md) (error): a built-in method or property is replaced or deleted
- [SK1002](sk-check/sk1002.md) (error): a built-in is redefined through Object.defineProperty, Object.assign or Reflect
- [SK1003](sk-check/sk1003.md) (error): the prototype of a built-in is changed
- [SK1004](sk-check/sk1004.md) (error): a global built-in is replaced or deleted

## SK2xxx: Slower under AOT

works under AOT, but slower.

- [SK2001](sk-check/sk2001.md) (warning): eval runs interpreted
- [SK2002](sk-check/sk2002.md) (warning): the Function constructor runs interpreted
- [SK2003](sk-check/sk2003.md) (warning): a timer is given a string of code
- [SK2004](sk-check/sk2004.md) (warning): import() with a computed specifier
- [SK2005](sk-check/sk2005.md) (warning): a tight loop is bounded by a number that may not be an integer
- [SK2006](sk-check/sk2006.md) (warning): a tight loop writes into a number[] by index
- [SK2007](sk-check/sk2007.md) (warning): an array method with a small callback runs over and over
- [SK2008](sk-check/sk2008.md) (warning): a `try` statement inside a tight loop
- [SK2009](sk-check/sk2009.md) (warning): WebAssembly runs in its interpreter in an AOT build
- [SK2010](sk-check/sk2010.md) (warning): `location.reload()` in an AOT build runs the app interpreted
- [SK2011](sk-check/sk2011.md) (warning): a worker or worklet the build cannot see runs interpreted in an AOT build

## SK3xxx: Typing

typing quality: code the type checker cannot vouch for.

- [SK3001](sk-check/sk3001.md) (warning): a dependency ships no type declarations
- [SK3002](sk-check/sk3002.md) (warning): a dependency's declarations use `any` in what the app imports
- [SK3003](sk-check/sk3003.md) (warning): the app's code uses `any` or suppresses type checking
- [SK3004](sk-check/sk3004.md) (warning): an ambient catch-all or untyped JavaScript makes imports `any`
- [SK3005](sk-check/sk3005.md) (warning): a double assertion: `as unknown as T`
- [SK3006](sk-check/sk3006.md) (warning): a type assertion the checker cannot verify
- [SK3007](sk-check/sk3007.md) (warning): a non-null or definite-assignment assertion
- [SK3008](sk-check/sk3008.md) (warning): the app's tsconfig turns strict checks off

## SK4xxx: CSS

CSS support and rendering compatibility.

- [SK4001](sk-check/sk4001.md) (warning): a CSS property Skathi does not support
- [SK4002](sk-check/sk4002.md) (warning): a CSS value Skathi does not apply
- [SK4003](sk-check/sk4003.md) (warning): a CSS selector that never matches in Skathi
- [SK4004](sk-check/sk4004.md) (warning): a CSS at-rule Skathi does not support
- [SK4005](sk-check/sk4005.md) (warning): CSS compatibility warnings in a dependency
- [SK4006](sk-check/sk4006.md) (warning): CSS rendering depends on the surrounding layout or paint
- [SK4008](sk-check/sk4008.md) (warning): prefixed font-smoothing
- [SK4009](sk-check/sk4009.md) (warning): color above SDR white that is clipped

## SK5xxx: Vue and Svelte

Vue and Svelte features that do not work, or work differently, in Skathi.

- [SK5001](sk-check/sk5001.md) (error): Vue Vapor mode
- [SK5002](sk-check/sk5002.md) (error): custom elements (web components)
- [SK5003](sk-check/sk5003.md) (error): HTML strings: `v-html`, `innerHTML`, `{@html}`
- [SK5004](sk-check/sk5004.md) (error): CSS modules: `<style module>`, `useCssModule()`
- [SK5008](sk-check/sk5008.md) (warning): vue-router web and hash history
- [SK5009](sk-check/sk5009.md) (warning): server-side rendering and hydration APIs
- [SK5010](sk-check/sk5010.md) (warning): `v-model.lazy`
- [SK5011](sk-check/sk5011.md) (warning): `<style lang>` preprocessors
- [SK5012](sk-check/sk5012.md) (warning): JSX and TSX files in development
- [SK5013](sk-check/sk5013.md) (warning): a dependency uses Vue or Svelte features Skathi does not support
- [SK5015](sk-check/sk5015.md) (error): feature unavailable in Svelte's native renderer
- [SK5016](sk-check/sk5016.md) (error): Svelte version lacks custom renderers

## SK6xxx: Permissions

permissions and modules that reach outside the app.

- [SK6001](sk-check/sk6001.md) (error): `skathi:ffi`, `skathi:process`, `skathi:serial`, `skathi:hid`, `skathi:usb` or a socket class of `skathi:network` is imported, but the app allows nothing for it
- [SK6002](sk-check/sk6002.md) (error): `dlopen()` or `Process.spawn()` names something the app does not allow
- [SK6003](sk-check/sk6003.md) (warning): the name given to `dlopen()` or `Process.spawn()` is not a literal
- [SK6004](sk-check/sk6004.md) (warning): a "permissions.process" entry finds its program on PATH or takes any arguments
- [SK6005](sk-check/sk6005.md) (warning): a dependency imports `skathi:ffi`, `skathi:process`, `skathi:fs`, `skathi:sqlite`, `skathi:serial`, `skathi:hid`, `skathi:usb` or a socket class of `skathi:network`
- [SK6008](sk-check/sk6008.md) (warning): an absolute path given to `fs.*` is not covered by "permissions.fs"
- [SK6009](sk-check/sk6009.md) (warning): a "permissions.fs" entry opens the whole home folder or a whole disk
- [SK6010](sk-check/sk6010.md) (warning): "permissions.serial" allows any serial port
- [SK6011](sk-check/sk6011.md) (warning): a "permissions.serial" USB rule names only a vendor, or a "permissions.hid" or "permissions.usb" rule names no product
- [SK6012](sk-check/sk6012.md) (warning): a "permissions.usb" rule opens protected interfaces
- [SK6013](sk-check/sk6013.md) (warning): a literal address given to `TcpSocket.connect()` is not covered by "permissions.network"
- [SK6014](sk-check/sk6014.md) (warning): a "permissions.network" rule lets the app connect to any host
- [SK6015](sk-check/sk6015.md) (error): unsupported Web Crypto operation
- [SK6016](sk-check/sk6016.md) (warning): P-256 is not recommended

## SK7xxx: numeric types and SIMD kernels

numeric types and SIMD kernels.

- [SK7001](sk-check/sk7001.md) (error): two `skathi:numeric` types meet in one operator
- [SK7002](sk-check/sk7002.md) (error): the Simd.kernelF32, Simd.kernelF64 or Simd.kernelI32 callback cannot be compiled
- [SK7003](sk-check/sk7003.md) (error): a SIMD kernel or reduction receives the wrong arguments in run()

## SK8xxx: installable packages: sk.config.json "package"

installable packages: sk.config.json "package".

- [SK8001](sk-check/sk8001.md) (error): sk.config.json "package" cannot be packaged as written
- [SK8002](sk-check/sk8002.md) (warning): sk.config.json "package" builds, but the package will lack something
- [SK8201](sk-check/sk8201.md) (warning): a DMG is made on macOS only
- [SK8202](sk-check/sk8202.md) (error): "package.macos.dmg" has a value of the wrong type or range
- [SK8203](sk-check/sk8203.md) (error): the DMG background image is missing or not a PNG or TIFF
- [SK8204](sk-check/sk8204.md) (error): a notarisation credential is written into sk.config.json
- [SK8205](sk-check/sk8205.md) (error): notarisation is asked for an app that is not signed with an identity
- [SK8208](sk-check/sk8208.md) (warning): a DMG layout setting has no effect

## Retired codes

- SK4007: every supported host renders what it warned about
- SK5005: checkbox and radio inputs work, with v-model, bind:checked and bind:group
- SK5006: Svelte `bind:value` on a `<select>` works
- SK5007: `<TransitionGroup>` moves and Svelte's `animate:` play
- SK5014: a Vue `<Transition>` waits for a CSS animation

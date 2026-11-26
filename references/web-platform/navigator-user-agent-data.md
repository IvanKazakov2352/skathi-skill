# navigator.userAgentData

> Structured information about the browser and platform.

Source: https://skathi.land/web-platform/navigator-user-agent-data/

- Kind: Property (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/userAgentData

## Behavior

- `getHighEntropyValues` is supported.

## Examples

### Detect Windows 11

```ts
async function isWindows11(): Promise<boolean> {
  const ua = navigator.userAgentData;
  if (ua.platform !== "Windows") return false;
  const { platformVersion } = await ua.getHighEntropyValues(["platformVersion"]);
  return Number(platformVersion.split(".")[0]) >= 13;
}
```

### Attach platform details to a bug report

```ts
const details = await navigator.userAgentData.getHighEntropyValues([
  "architecture",
  "bitness",
  "platformVersion",
  "uaFullVersion",
]);
report.environment = JSON.stringify(details);
```

## Edge cases

- `platform` is `"Windows"`, `"macOS"` or `"Linux"`, and `mobile` is always `false`.
- On Windows, `platformVersion` follows Chromium: 13.0.0 and above is Windows 11, 1.0.0 to 10.0.0 is Windows 10.
- Unknown hints are left out of the result. `brands`, `mobile` and `platform` are always included.
- `brands` holds a GREASE entry (`Not)A;Brand`) and the runtime's own product, with major versions; `fullVersionList` has the full ones.
- `architecture` is `"x86"` or `"arm"`, `formFactors` is `["Desktop"]`, `model` is `""` and `wow64` is `false`.

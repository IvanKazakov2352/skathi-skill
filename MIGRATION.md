# Migration and regression gates · 0.14 → 0.15

Read [what changed](WHATS-NEW.md) for intent. If starting on 0.13 or older, include the [0.14 regression gates](MIGRATION-0.14.md) as well. You do not need to install an intermediate version merely to read its checklist. For fixes on a pinned version, stop before upgrading.

## Before editing

Record the lockfile, resolved CLI and runtime, host, edition, OS, CPU, GPU and package mode. Capture a small reproduction, a known-good release artifact and its symbols. Back up persistent data before tests that write it. Do not mix hosts, payloads and symbols from separate builds.

## Upgrade only when requested

For an existing Bun app using the standard packages, on its own branch:

```sh
bun add @skathi-native/runtime@^0.15.0
bun add -d @skathi-native/cli@^0.15.0
bunx sk check
bunx sk build
```

Keep the project's package manager and scripts. Align the Rust skathi crate, direct gpui dependencies or Skathi.Hosting as applicable. Preserve feature selection. Regenerate native declarations and check them against the real host. Keep a baseline without experimental trimming. Do not assume a dev build tests a packaged one.

## What can break without a type error

| Area | Probe | Pass condition |
| --- | --- | --- |
| Inline content | Compare narrow and wide text with a badge, link, hyphen, bracket and localized text | Correct wraps and hit targets. Inline padding does not force the old height. Pin a specific family only where typography demands it. |
| Fixed overlays | Scroll nested panels with and without a transformed or filtered ancestor | The overlay tracks the intended containing block; no duplicate correction via JavaScript. |
| Paint | Check fractional DPI, pixel stops, chained filters, mask edges | CSS pixels scale correctly, written filter order is intentional and there are no negative amounts invalidating the declaration. |
| Network | Simulate a normal response, HTTP error and disconnection after headers | The consumer catches failed reads; no false success, stale spinner or partial file promoted as complete. |
| Surfaces | Click a viewport, type, then move focus away during a press | Keyboard routing matches intent. Use nofocus only if previous non-focusing behavior is required. |
| GPU recovery | Review exhaustive event matches and simulate recovery where possible | Release stale objects on loss, rebuild on DeviceReady, and account for on_frame reporting only frames presented after registration. |
| Release | Compare equivalent application journeys in baseline and optimized artifacts | Critical and lazy paths both run. Save the exact symbols and build identifiers. |

## Decision and rollback

Record baseline → result → evidence → remaining platform gaps. If a new flag is the only failing variable, revert it and repeat the same test. If reverting the upgrade, restore the pinned packages, matching host and rebuilt payload together. Restore data only from an approved snapshot, never by deleting a profile. Do not claim a native pass when only static checks ran.

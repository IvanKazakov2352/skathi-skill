# flex-grow

> Sets how much of the free space in a flex container an item takes.

Source: https://skathi.land/css/flex-grow/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flex-grow

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `1` | Supported | 0.2.0 |  |

## Examples

### Push the last status bar items to the right

```vue
<template>
  <footer class="status-bar">
    <span>Ln 12, Col 4</span>
    <span class="spacer" />
    <span>UTF-8</span>
    <span>TypeScript</span>
  </footer>
</template>

<style scoped>
.status-bar {
  display: flex;
  gap: 12px;
}
.spacer {
  flex-grow: 1;
}
</style>
```

## Related

- [flex](flex.md)
- [flex-shrink](flex-shrink.md)
- [flex-basis](flex-basis.md)

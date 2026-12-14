# flex

> Sets how a flex item grows, shrinks and what size it starts from, in one declaration.

Source: https://skathi.land/css/flex/

- Kind: Shorthand (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flex

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |

## Examples

### Split a window into a fixed sidebar and a flexible pane

```css
.workspace {
  display: flex;
  height: 100%;
}
.sidebar {
  flex: none;
  width: 240px;
}
.editor {
  flex: 1;
  min-width: 0;
}
```

### Share a toolbar's space two to one

```css
.find-bar {
  display: flex;
  gap: 8px;
}
.find-input {
  flex: 2;
}
.replace-input {
  flex: 1;
}
```

## Limitations

- `flex-basis: content` and `flex-basis: min-content` are not supported.

## Related

- [flex-grow](flex-grow.md)
- [flex-shrink](flex-shrink.md)
- [flex-basis](flex-basis.md)

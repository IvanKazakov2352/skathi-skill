# Tailwind CSS 4

> The CSS-first version of the Tailwind utility framework, configured from the stylesheet.

Source: https://skathi.land/css/feature-tailwind-4/

- Kind: Feature (Stylesheets)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial

## Behavior

- Run `bun add -d tailwindcss @tailwindcss/postcss` and add `@import "tailwindcss";` to the app stylesheet. An app using the Tailwind Vite or CLI integration already has the compiler.
- Use `@theme` for design tokens. `sk dev` scans source edits and reloads the generated utilities. A Vite build uses the app's own plugin.

## Examples

### Set a theme color in the app stylesheet

Use `bg-surface` on a card or `dark:bg-surface` for its dark appearance.

```css
@import "tailwindcss";

@theme {
  --color-surface: #1e1e22;
}
```

### Use the theme in a Vue or Svelte component

Put this in the component's <style> block. The reference makes theme values available without duplicating the utilities.

```css
@reference "./app.css";

.card {
  @apply rounded-lg bg-surface p-4 text-white;
}
```

## Edge cases

- Keep class names complete in source so Tailwind can find them. Choose between `p-4` and `p-6` instead of assembling the name from a number.
- Tailwind 4 takes its configuration from CSS. A Tailwind 3 app keeps using its config file.

## Limitations

- On the element itself, `blur-*`, `drop-shadow-*`, `brightness-*` and `grayscale` work. Backdrop filters support blur, brightness, grayscale and saturation.
- Float and clear, multi-column layout, tables, resize handles, blend modes, the `rtl:` variant and 3D transforms do not work on native elements.

## Related

- [Tailwind CSS 3.4](feature-tailwind-3.md)
- [@layer](at-layer.md)
- [@property](at-property.md)

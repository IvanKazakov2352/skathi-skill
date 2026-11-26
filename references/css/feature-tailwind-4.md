# Tailwind CSS 4

> The CSS-first version of the Tailwind utility framework, configured from the stylesheet.

Source: https://skathi.land/css/feature-tailwind-4/

- Kind: Feature (Stylesheets)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned

## Examples

### Instead: configure Tailwind 3.4 from a config file

Saved as `tailwind.config.js`, in place of a v4 `@import "tailwindcss"` and `@theme` sheet; install it with `bun add -d tailwindcss@3`.

```ts
export default {
  content: ["./src/**/*.{vue,ts}"],
  theme: {
    extend: {
      colors: { surface: "#1e1e22" },
    },
  },
};
```

## Limitations

- The built-in Tailwind compiler requires version 3. Cascade layers emitted by version 4 are dropped by the renderer.

## Instead

Use Tailwind CSS 3.4.

## Related

- [Tailwind CSS 3.4](feature-tailwind-3.md)
- [@layer](at-layer.md)
- [@property](at-property.md)

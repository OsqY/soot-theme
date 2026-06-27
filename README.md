# Soot Theme for Zed

A theme extension for the [Zed](https://zed.dev) editor with a monochrome,
dot-matrix inspired aesthetic influenced by the industrial design language of
**Nothing Technology**.

> Fan-made community theme. Not affiliated with or endorsed by Nothing
> Technology Limited. Product descriptions reference design inspiration only.
> See [`docs/sources.md`](./docs/sources.md).

## Themes

10 variants in one family, each available **opaque** (default, safe everywhere)
and **blurred** (acrylic/window blur pass-through on Windows & macOS; degrades
gracefully to opaque on Linux).

| Theme | Appearance | Accent |
|-------|------------|--------|
| **Soot Glyph** *(default)* | dark | red |
| Soot Glyph Blurred | dark | red |
| Soot White | light | red |
| Soot White Blurred | light | red |
| Soot Milk | light | red |
| Soot Milk Blurred | light | red |
| Soot Orange Dark | dark | orange |
| Soot Orange Dark Blurred | dark | orange |
| Soot Orange Light | light | orange |
| Soot Orange Light Blurred | light | orange |

`Soot Glyph` is the highlighted default.

Full design rationale, palette tokens, and roadmap: [`SPEC.md`](./SPEC.md).

## Install as a dev extension (local)

1. Zed -> command palette -> `zed: extensions`.
2. Click **Install Dev Extension** -> select this repository folder.
3. Open the theme selector: `theme selector: toggle` (`Ctrl-K Ctrl-T`) and pick
   a `Soot ...` theme.
4. For verbose logs while iterating: `zed --foreground`.

> Themes are pure JSON -- **no Rust/cargo toolchain required** to build/install.

## Recommended fonts (optional)

Themes can't change fonts, but these pair well with the monochrome aesthetic.
Add to your `~/.config/zed/settings.json`:

```jsonc
{
  "ui_font_family": "Inter",
  "buffer_font_family": "Lettera Mono" // or "Geist Mono" for an alternative mono
}
```

Sources for fonts are listed in [`docs/sources.md`](./docs/sources.md) -- the
extension does not bundle any fonts.

## Rebuild the theme file

The committed `themes/soot.json` is generated; regenerate after palette edits:

```bash
node scripts/build.js
```

## License

MIT -- see [`LICENSE`](./LICENSE).
# Orca Readable Chat Themes

A content-only (`execution: "data"`) theme pack for [Orca](https://github.com/stablyai/orca) tuned for comfortable long-form Markdown reading in Orca native chat.

## What It Improves

Most third-party Orca app themes omit the `--chat-*` tokens, leaving Orca's native chat with:

- `1px` hard borders around every inline `<code>` chip (heavy visual clutter when replies mention paths or identifiers);
- bold text painted in the exact same color as regular body text;
- dark mode canvas near pure `#0a0a0a` with minimal visual separation for code blocks and user bubbles.

Every theme in this pack preserves its original UI palette and syntax `tokenColors`, while adding contrast-checked (`>= 4.5:1` WCAG AA) chat tokens:

- `--chat-inline-code-border: transparent` (borderless soft inline code pills)
- Lifted `--chat-bold-foreground` for clear visual hierarchy when scanning replies
- Softly tinted `--chat-inline-code`, `--chat-code-block`, `--chat-user-message`, and `--chat-selection`
- Readable `--text-link` and `--chat-muted-foreground` verified across all surface layers

## Included Themes (14)

### Built-in Soft Pair
- **Readable Chat Dark** (`dark`) — soft `#1a1b1f` dark canvas with crisp white emphasis
- **Readable Chat Light** (`light`) — clean paper light canvas with soft gray code pills

### Ayu Variants (3)
- **Ayu Dark (Readable Chat)** (`dark`)
- **Ayu Mirage (Readable Chat)** (`dark`)
- **Ayu Light (Readable Chat)** (`light`)

### GitHub Variants (5)
- **GitHub Dark Default (Readable Chat)** (`dark`)
- **GitHub Dark Dimmed (Readable Chat)** (`dark`)
- **GitHub Dark High Contrast (Readable Chat)** (`dark`)
- **GitHub Light Default (Readable Chat)** (`light`)
- **GitHub Light High Contrast (Readable Chat)** (`light`)

### VS Code Default Variants (4)
- **VS Code Dark Modern (Readable Chat)** (`dark`)
- **VS Code Dark+ (Readable Chat)** (`dark`)
- **VS Code Light Modern (Readable Chat)** (`light`)
- **VS Code Light+ (Readable Chat)** (`light`)

## Installation

Install directly from GitHub via the Orca CLI (no approval prompt needed; content-only theme pack):

```bash
orca plugin install Linfee/orca-readable-chat-themes
```

Update later on any machine:

```bash
orca plugin update linfee.readable-chat-theme
```

Select your preferred Light and Dark variants in **Settings → Appearance → Light theme / Dark theme** (or from **Plugins → Installed → Readable Chat Themes**).

## Recommended Companion Chat Settings

Orca theme plugins only control colors (not font size, line height, or spacing). For the best reading experience, pair any theme above with these built-in settings under **Settings → Chat → Appearance**:

1. **Match terminal interface**: **Off** (keeps prose in your system sans-serif font instead of your monospace terminal font and prevents terminal colors from overriding `--chat-*` tokens)
2. **Text size**: **14px** or **15px** (or press `⌘=` in any chat pane)
3. **Code text size**: **12px** (1–2px smaller than body text)
4. **Contrast**: **120–135** (lifts body text above Orca's default 88% mix)

## Development & Validation

Validate the manifest and all theme artifacts locally with Orca's built-in validator:

```bash
orca plugin validate .
```

## License

MIT License — see [LICENSE](./LICENSE).

Derived theme palettes and syntax `tokenColors` for the Ayu, GitHub, and VS Code variants are adapted from upstream MIT-licensed themes; see [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for full attributions and license texts.

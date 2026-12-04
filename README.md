# Orca Readable Chat Themes

A content-only (`execution: "data"`) theme pack for [Orca](https://github.com/stablyai/orca) tuned for comfortable long-form Markdown reading in Orca native chat.

## What It Improves

Most third-party Orca app themes omit the `--chat-*` tokens, leaving Orca's native chat with:

- `1px` hard borders around every inline `<code>` chip (heavy visual clutter when replies mention paths or identifiers);
- bold text painted in the exact same color as regular body text;
- dark mode canvas near pure `#0a0a0a` with minimal visual separation for code blocks and user bubbles.

Every theme in this pack preserves its original UI palette and syntax `tokenColors`, while establishing a clear **4-tier visual reading hierarchy** verified against Orca's WCAG AA (`>= 4.5:1`) contrast rules:

- **Tier 1 · Bold & section anchors (`--chat-bold-foreground`)**: soft theme-tinted off-white on dark themes (glare-free, matching each palette's temperature) and deep ink black on light themes so headings and key phrases stand out cleanly without visual noise
- **Tier 2 · Calm body prose (`--foreground`)**: softly balanced foreground leaving clear luminance headroom for emphasis
- **Tier 3 · Accent inline code (`--chat-inline-code` / `--chat-inline-code-foreground`)**: borderless (`--chat-inline-code-border: transparent`) softly tinted pills with theme-native cool cyan/teal (dark) or clean slate-blue (light) code text so model IDs, paths, and symbols separate cleanly from prose
- **Tier 4 · Recessed metadata (`--chat-muted-foreground`)**: quiet secondary layer for reasoning rows, timestamps, and tool summaries, plus soft `--chat-code-block`, `--chat-user-message`, and `--chat-selection` surfaces

## Included Themes (36)

### Built-in Soft Pair (2)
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

### Catppuccin Variants (4)
- **Catppuccin Mocha (Readable Chat)** (`dark`)
- **Catppuccin Macchiato (Readable Chat)** (`dark`)
- **Catppuccin Frappé (Readable Chat)** (`dark`)
- **Catppuccin Latte (Readable Chat)** (`light`)

### Tokyo Night Variants (3)
- **Tokyo Night (Readable Chat)** (`dark`)
- **Tokyo Night Storm (Readable Chat)** (`dark`)
- **Tokyo Night Light (Readable Chat)** (`light`)

### One Dark Pro Variants (3)
- **One Dark Pro (Readable Chat)** (`dark`)
- **One Dark Pro Flat (Readable Chat)** (`dark`)
- **One Dark Pro Darker (Readable Chat)** (`dark`)

### Dracula (1)
- **Dracula (Readable Chat)** (`dark`)

### Nord (1)
- **Nord (Readable Chat)** (`dark`)

### Gruvbox Variants (2)
- **Gruvbox Dark (Readable Chat)** (`dark`)
- **Gruvbox Light (Readable Chat)** (`light`)

### Rosé Pine Variants (3)
- **Rosé Pine (Readable Chat)** (`dark`)
- **Rosé Pine Moon (Readable Chat)** (`dark`)
- **Rosé Pine Dawn (Readable Chat)** (`light`)

### Night Owl Variants (2)
- **Night Owl (Readable Chat)** (`dark`)
- **Night Owl Light (Readable Chat)** (`light`)

### Solarized Variants (2)
- **Solarized Dark (Readable Chat)** (`dark`)
- **Solarized Light (Readable Chat)** (`light`)

### Classic Monokai (1)
- **Classic Monokai (Readable Chat)** (`dark`) — original MIT-compatible classic Monokai palette (`#272822` canvas with vivid green, pink, cyan, orange, yellow, and purple syntax colors)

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
4. **Contrast**: **100** (default — preserves the 88% body mix so bold anchors and accented inline code keep maximum visual separation from body prose)

## Development & Validation

Validate the manifest and all theme artifacts locally with Orca's built-in validator:

```bash
orca plugin validate .
```

## License

MIT License — see [LICENSE](./LICENSE).

Derived theme palettes and syntax `tokenColors` are adapted from upstream MIT-licensed open-source themes; see [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for full attributions and license texts.

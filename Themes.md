# Themes

Theme selection, customization, and creation guide for mbtop.

## Available Themes

mbtop includes 37+ built-in themes:

| Theme | Style | Description |
|-------|-------|-------------|
| Default | Dark | Built-in default theme |
| TTY | Minimal | Safe for basic terminals |
| Dracula | Dark | Popular dark theme |
| Nord | Dark | Arctic color palette |
| Gruvbox Dark | Dark | Retro groove colors |
| Gruvbox Light | Light | Light gruvbox variant |
| Solarized Dark | Dark | Precision colors |
| Solarized Light | Light | Light solarized variant |
| Tokyo Night | Dark | Tokyo-inspired colors |
| Tokyo Storm | Dark | Stormy Tokyo variant |
| Kanagawa Wave | Dark | Japanese-inspired |
| Kanagawa Lotus | Light | Light kanagawa variant |
| Everforest Dark | Dark | Nature-inspired dark |
| Everforest Light | Light | Nature-inspired light |
| Adwaita Dark | Dark | GNOME-style dark |
| Adwaita Light | Light | GNOME-style light |
| Matcha Dark Sea | Dark | Green tea theme |
| Night Owl | Dark | Low contrast dark |
| Horizon | Dark | Warm dark theme |
| Phoenix Night | Dark | Vibrant dark |
| Twilight | Dark | Subtle dark theme |

## Changing Themes

### Via Menu

1. Press `m` to open menu
2. Navigate to "Options"
3. Select "Color theme"
4. Browse and select theme

### Via Command Line

```bash
mbtop --theme dracula
```

### Via Configuration

Edit `~/.config/mbtop/mbtop.conf`:

```
color_theme = "dracula"
```

## Theme Locations

mbtop searches for themes in order:

1. `../share/mbtop/themes/` (relative to binary)
2. `~/.config/mbtop/themes/` (user custom themes)

## Creating Custom Themes

### Theme File Format

Create a `.theme` file with color definitions:

```bash
# ~/.config/mbtop/themes/my-theme.theme

# Main colors
theme[main_bg]="#1a1b26"
theme[main_fg]="#a9b1d6"
theme[title]="#7aa2f7"
theme[hi_fg]="#7dcfff"
theme[selected_bg]="#33467c"
theme[selected_fg]="#c0caf5"
theme[inactive_fg]="#565f89"
theme[graph_text]="#c0caf5"
theme[proc_misc]="#f7768e"

# Box borders
theme[cpu_box]="#7aa2f7"
theme[mem_box]="#9ece6a"
theme[net_box]="#bb9af7"
theme[proc_box]="#7dcfff"
theme[div_line]="#565f89"

# Gradients (start, mid, end)
theme[temp_start]="#9ece6a"
theme[temp_mid]="#e0af68"
theme[temp_end]="#f7768e"

theme[cpu_start]="#7aa2f7"
theme[cpu_mid]="#7dcfff"
theme[cpu_end]="#bb9af7"

theme[free_start]="#565f89"
theme[free_mid]=
theme[free_end]=

theme[used_start]="#f7768e"
theme[used_mid]="#ff9e64"
theme[used_end]="#e0af68"

theme[download_start]="#9ece6a"
theme[download_mid]="#73daca"
theme[download_end]="#7dcfff"

theme[upload_start]="#f7768e"
theme[upload_mid]="#ff9e64"
theme[upload_end]="#e0af68"
```

### Color Format Options

| Format | Example | Description |
|--------|---------|-------------|
| Hex | `"#RRGGBB"` | Standard hex color |
| Grayscale | `"#BW"` | Black/white shorthand |
| RGB Decimal | `"255 128 0"` | RGB decimal values |

### Gradient Configuration

Gradients support 1-3 colors:

```bash
# Single color (no gradient)
theme[cpu_start]="#7aa2f7"
theme[cpu_mid]=
theme[cpu_end]=

# Two colors (start to end)
theme[cpu_start]="#7aa2f7"
theme[cpu_mid]=
theme[cpu_end]="#bb9af7"

# Three colors (full gradient)
theme[cpu_start]="#7aa2f7"
theme[cpu_mid]="#7dcfff"
theme[cpu_end]="#bb9af7"
```

## Theme Variables Reference

### Main Colors

| Variable | Purpose |
|----------|---------|
| `main_bg` | Background color |
| `main_fg` | Main text color |
| `title` | Box titles |
| `hi_fg` | Highlighted text (shortcuts) |
| `selected_bg` | Selected item background |
| `selected_fg` | Selected item text |
| `inactive_fg` | Inactive/dimmed text |
| `graph_text` | Text overlaid on graphs |
| `proc_misc` | Process panel accents |

### Box Borders

| Variable | Purpose |
|----------|---------|
| `cpu_box` | CPU panel border |
| `mem_box` | Memory panel border |
| `net_box` | Network panel border |
| `proc_box` | Process panel border |
| `div_line` | Divider lines |

### Temperature Gradient

| Variable | Purpose |
|----------|---------|
| `temp_start` | Cool temperature |
| `temp_mid` | Medium temperature |
| `temp_end` | Hot temperature |

### CPU Gradient

| Variable | Purpose |
|----------|---------|
| `cpu_start` | Low CPU usage |
| `cpu_mid` | Medium CPU usage |
| `cpu_end` | High CPU usage |

### Memory Gradients

| Variable | Purpose |
|----------|---------|
| `free_start/mid/end` | Free memory |
| `cached_start/mid/end` | Cached memory |
| `available_start/mid/end` | Available memory |
| `used_start/mid/end` | Used memory |

### Network Gradients

| Variable | Purpose |
|----------|---------|
| `download_start/mid/end` | Download graph |
| `upload_start/mid/end` | Upload graph |

## Configuration Options

### True Color Support

```
truecolor = true
```

Enables 24-bit color. Disable for older terminals:

```
truecolor = false
```

### Theme Background

Control background transparency:

```
theme_background = true   # Use theme background
theme_background = false  # Transparent background
```

### Force TTY Mode

For basic terminal compatibility:

```
force_tty = true
```

## Troubleshooting

### Colors Look Wrong

1. Check terminal supports true color:
   ```bash
   echo $COLORTERM
   # Should show "truecolor" or "24bit"
   ```

2. Try disabling true color:
   ```bash
   mbtop --low-color
   ```

### Theme Not Found

Verify theme file location:

```bash
ls ~/.config/mbtop/themes/
ls /usr/local/share/mbtop/themes/
```

### Creating TTY-Safe Themes

Use only basic colors (0-15) for TTY compatibility:

```bash
theme[main_bg]="#000000"  # Black
theme[main_fg]="#FFFFFF"  # White
theme[title]="#00FF00"    # Green
theme[hi_fg]="#FFFF00"    # Yellow
```

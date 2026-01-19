# Quick Start

Get up and running with mbtop in minutes.

## First Launch

```bash
mbtop
```

You'll see the default layout with CPU, Memory, Network, and Process panels.

## Interface Overview

```mermaid
graph TB
    subgraph "Default Layout"
        CPU["CPU Panel - Top Left"]
        MEM["Memory Panel - Top Right"]
        NET["Network Panel - Middle Right"]
        PROC["Process Panel - Bottom"]
    end

    subgraph "Apple Silicon Extras"
        GPU["GPU Panel - Shows GPU metrics"]
        PWR["Power Panel - CPU/GPU/ANE watts"]
    end
```

## Essential Keys

| Key | Action |
|-----|--------|
| `q` | Quit mbtop |
| `m` or `ESC` | Open main menu |
| `h` or `?` | Show help/keybindings |
| `p` | Cycle through layout presets |
| `+` / `-` | Increase/decrease update rate |

## Panel Toggles

| Key | Panel |
|-----|-------|
| `1` | Toggle CPU panel |
| `2` | Toggle Memory panel |
| `3` | Toggle Network panel |
| `4` | Toggle Process panel |
| `0` | Toggle GPU panel (Apple Silicon) |
| `7` | Toggle Power panel (Apple Silicon) |

## Navigating Processes

```mermaid
flowchart LR
    A[Arrow Keys] --> B[Navigate List]
    C[Enter] --> D[View Details]
    E[f or /] --> F[Filter Processes]
    G[e] --> H[Toggle Tree View]
```

| Key | Action |
|-----|--------|
| Up/Down | Navigate process list |
| Enter | Open detailed view |
| `f` or `/` | Filter by name |
| `e` | Toggle tree view |
| `r` | Reverse sort order |
| Left/Right | Change sort column |

## Quick Configuration

### Change Theme

1. Press `m` to open menu
2. Navigate to "Options"
3. Select "Color theme"
4. Choose from 37+ themes

### Change Update Rate

- Press `+` to speed up (more CPU usage)
- Press `-` to slow down (less CPU usage)
- Default: 1000ms (1 second)

### Enable GPU Panel (Apple Silicon)

1. Press `0` to show GPU panel
2. Or press `m` > Options > shown_boxes > add "gpu"

### Enable Power Panel (Apple Silicon)

1. Press `7` to show Power panel
2. Shows CPU, GPU, and ANE power consumption

## Layout Presets

mbtop includes 104+ layout configurations. Cycle through them:

- Press `p` to go to next preset
- Press `P` (Shift+p) for previous preset
- Press `1-4` for quick preset selection

## Mouse Support

- Click on panels to interact
- Click column headers to sort processes
- Drag scrollbars in panels
- Click menu items to select

## Vim Keys Mode

Enable in Options > vim_keys for:

| Key | Action |
|-----|--------|
| `h` | Left |
| `j` | Down |
| `k` | Up |
| `l` | Right |
| `g` | Go to start |
| `G` | Go to end |

## Command Line Options

```bash
# Show help
mbtop --help

# Use specific theme
mbtop --theme dracula

# Low color mode (256 colors)
mbtop --low-color

# TTY safe mode
mbtop --tty

# Set update interval
mbtop --update 500

# Debug mode
mbtop --debug
```

## Next Steps

- [Settings Menu](Settings-Menu.md) - Full configuration reference
- [Keyboard Shortcuts](Keyboard-Shortcuts.md) - All keybindings
- [Preset Builder](Preset-Builder.md) - Custom layouts
- [Themes](Themes.md) - Theme customization

## Tips

1. **Resize Terminal** - mbtop adapts to terminal size. Larger = more detail.
2. **Use Presets** - Press `p` to find a layout that fits your workflow.
3. **Filter Processes** - Press `f` and type to find specific processes.
4. **Tree View** - Press `e` to see parent-child relationships.
5. **GPU Monitoring** - Apple Silicon shows per-process GPU usage.

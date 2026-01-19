# Keyboard Shortcuts

Complete reference of all mbtop keyboard shortcuts.

## Global Controls

| Key | Action |
|-----|--------|
| `q` | Quit application |
| `ESC` or `m` | Open/close main menu |
| `F1`, `?`, `H` | Show help/keybindings |
| `F2` or `o` | Open options menu |
| `Ctrl+R` | Force refresh display |
| `Ctrl+C` | Quit (interrupt) |

## Layout & Presets

| Key | Action |
|-----|--------|
| `p` | Next layout preset |
| `P` (Shift+p) | Previous layout preset |
| `1-4` | Quick preset selection |
| `+` | Increase update rate (faster) |
| `-` | Decrease update rate (slower) |

## Panel Toggles

```mermaid
graph LR
    subgraph "Number Keys"
        K0["0 - GPU"]
        K1["1 - CPU"]
        K2["2 - Memory"]
        K3["3 - Network"]
        K4["4 - Process"]
        K6["6 - ANE Split"]
        K7["7 - Power"]
    end
```

| Key | Panel | Notes |
|-----|-------|-------|
| `0` | GPU Panel | Apple Silicon only |
| `1` | CPU Panel | Toggle visibility |
| `2` | Memory Panel | Cycles vertical/horizontal when disks hidden |
| `3` | Network Panel | Cycles hidden/stacked/beside |
| `4` | Process Panel | Cycles through layouts |
| `6` | ANE Split View | Splits GPU/ANE graphs (Apple Silicon) |
| `7` | Power Panel | Apple Silicon only |

## Process List Navigation

### Basic Navigation

| Key | Action |
|-----|--------|
| `Up` / `Down` | Move selection |
| `Page Up` / `Page Down` | Page through list |
| `Home` | Jump to first process |
| `End` | Jump to last process |
| `Enter` | Open detailed view |
| `ESC` | Close detailed view |

### Vim-Style Navigation (when enabled)

| Key | Action |
|-----|--------|
| `h` | Move left (change column) |
| `j` | Move down |
| `k` | Move up |
| `l` | Move right (change column) |
| `g` | Go to start of list |
| `G` | Go to end of list |

## Process List Actions

### Sorting

| Key | Action |
|-----|--------|
| `Left` / `Right` | Change sort column |
| `r` | Reverse sort order |
| Click header | Sort by that column |

### Filtering & Search

| Key | Action |
|-----|--------|
| `f` or `/` | Enter filter mode |
| `Delete` | Clear filter |
| `Enter` | Apply filter |
| `ESC` | Cancel filter |

### View Modes

| Key | Action |
|-----|--------|
| `e` | Toggle tree view |
| `c` | Toggle per-core CPU mode |
| `%` | Toggle memory display (% vs bytes) |
| `u` | Pause/resume process updates |
| `F` | Follow selected process |

### Tree View Controls

| Key | Action |
|-----|--------|
| `+` or `Space` | Expand node |
| `-` or `Space` | Collapse node |
| `C` | Toggle expanded/collapsed state |

### Process Actions

| Key | Action |
|-----|--------|
| `K` (Shift+k) | Kill selected process |
| `s` | Send signal to process |
| `N` | Rename process (display name) |

## Memory Panel

| Key | Action |
|-----|--------|
| `i` | Toggle "used" memory |
| `d` | Toggle "available" memory |
| `M` or `B` | Toggle units (bytes vs %) |
| `T` | Toggle swap display |
| `S` | Toggle shared memory |
| `V` | Toggle VRAM (Apple Silicon) |
| `y` | Toggle display mode |
| `a` | Show all categories |
| `z` | Hide optional categories |

## Network Panel

| Key | Action |
|-----|--------|
| `Tab` | Cycle through interfaces |
| `t` | Toggle throughput display |
| `i` | Toggle interface info |

## Menu Navigation

| Key | Action |
|-----|--------|
| `Up` / `Down` | Navigate items |
| `Enter` | Select item |
| `ESC` | Close menu / Go back |
| `Left` / `Right` | Change value (sliders) |
| `Tab` | Next field |
| `Shift+Tab` | Previous field |

## Quick Reference Card

```
+------------------+------------------+------------------+
|    GLOBAL        |    PROCESS       |    PANELS        |
+------------------+------------------+------------------+
| q     Quit       | Up/Down Navigate | 0  GPU           |
| m     Menu       | f     Filter     | 1  CPU           |
| ?     Help       | e     Tree view  | 2  Memory        |
| p     Preset     | r     Reverse    | 3  Network       |
| +/-   Speed      | K     Kill       | 4  Process       |
|                  | Enter Details    | 7  Power         |
+------------------+------------------+------------------+
```

## Customization

### Enable Vim Keys

In Options menu or config file:

```
vim_keys = true
```

### Disable Mouse

```
disable_mouse = true
```

## Mouse Controls

| Action | Effect |
|--------|--------|
| Click panel | Focus panel |
| Click header | Sort by column |
| Click process | Select process |
| Double-click | Open details |
| Drag scrollbar | Scroll content |
| Click menu item | Select option |

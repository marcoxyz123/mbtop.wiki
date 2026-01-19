# Memory Panel

Memory and disk usage monitoring.

## Overview

The Memory (MEM) panel displays RAM utilization, swap usage, and disk information with detailed breakdowns of memory categories.

```mermaid
graph TB
    subgraph "Memory Panel Components"
        RAM["RAM Usage Graph"]
        Categories["Memory Categories"]
        Swap["Swap Usage"]
        VRAM["GPU Memory (Apple Silicon)"]
        Disks["Disk Information"]
    end
```

## Displayed Metrics

### Memory Categories

| Category | Description |
|----------|-------------|
| Used | Memory actively in use by applications |
| Available | Memory that can be allocated |
| Cached | Filesystem cache (can be freed) |
| Free | Completely unused memory |
| Shared | Memory shared between processes |

### Swap

| Metric | Description |
|--------|-------------|
| Used | Swap space currently in use |
| Free | Available swap space |
| Total | Total swap capacity |

### GPU Memory (Apple Silicon)

| Metric | Description |
|--------|-------------|
| VRAM Used | GPU-allocated unified memory |
| VRAM Total | Total GPU memory available |

### Disk Information

For each mounted disk:

| Metric | Description |
|----------|-------------|
| Name | Device name (e.g., disk1s1) |
| Mount Point | Where filesystem is mounted |
| Type | Filesystem type (APFS, HFS+) |
| Total | Total disk capacity |
| Used | Space currently used |
| Free | Available space |
| Used % | Percentage utilized |
| I/O Read | Read operations per second |
| I/O Write | Write operations per second |

## Configuration Options

### Display Options

| Option | Values | Description |
|--------|--------|-------------|
| `show_disks` | true/false | Show disk information |
| `mem_horizontal` | true/false | Horizontal layout |
| `graph_symbol_mem` | braille/block/tty | Graph style |

### Category Toggles

Individual memory categories can be shown/hidden via keyboard or config.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `2` | Toggle Memory panel |
| `i` | Toggle "used" memory |
| `d` | Toggle "available" memory |
| `M` or `B` | Toggle units (bytes/%) |
| `T` | Toggle swap display |
| `S` | Toggle shared memory |
| `V` | Toggle VRAM display |
| `y` | Toggle display mode |
| `a` | Show all categories |
| `z` | Hide optional categories |

## Memory Layout Modes

### Vertical Layout (Default)

```
+------------------+
| Memory Graph     |
|------------------|
| Used:    8.5 GB  |
| Cached:  4.2 GB  |
| Free:    3.3 GB  |
|------------------|
| Swap:    0.0 GB  |
+------------------+
```

### Horizontal Layout

```
+----------------------------------------+
| Memory Graph                            |
| Used: 8.5 GB | Cached: 4.2 GB | Free: 3.3 GB
+----------------------------------------+
```

Toggle with `mem_horizontal` option.

## Disk Display

### Layout

```
+------------------+
| /dev/disk1s1     |
| Mount: /         |
| Type: APFS       |
| 245GB / 500GB    |
| [=========>    ] |
| R: 12 MB/s       |
| W:  5 MB/s       |
+------------------+
```

### I/O Activity Graph

Real-time disk I/O activity shown as a mini graph for each disk.

## Apple Silicon Memory

### Unified Memory Architecture

On Apple Silicon, memory is shared between CPU and GPU:

```mermaid
flowchart LR
    A[Unified Memory Pool] --> B[CPU Allocation]
    A --> C[GPU Allocation]
    A --> D[Neural Engine]
```

- No separate VRAM
- GPU memory is allocated from same pool
- Memory bandwidth shared across all units

### VRAM Display

The VRAM metric shows GPU-allocated unified memory:
- Allocated by graphics drivers
- Used for textures, framebuffers
- Part of total system memory

## Technical Details

### Memory Data Structure

```cpp
struct mem_info {
    unordered_map<string, uint64_t> stats;      // Raw byte values
    unordered_map<string, deque<long long>> percent;  // Historical %
    unordered_map<string, disk_info> disks;     // Per-disk info
    vector<string> disks_order;                 // Display order
};
```

### Data Sources

| Platform | Source |
|----------|--------|
| macOS | `host_statistics64()` |
| macOS Disks | `getfsstat()`, `statvfs()` |
| Swap | `sysctl vm.swapusage` |

## Display Modes

### Percentage Mode

Shows memory as percentage of total:

```
Used: 53% | Available: 47%
```

### Bytes Mode

Shows memory in bytes (auto-scaled):

```
Used: 8.5 GB | Available: 7.5 GB
```

Toggle with `M` or `B` key.

## Troubleshooting

### Disk Not Showing

1. Check if disk is mounted
2. Network disks may be filtered
3. Verify disk permissions

### Memory Values Inconsistent

1. Memory categories may overlap
2. "Available" includes cached
3. Compare with Activity Monitor

### VRAM Shows 0

1. VRAM requires Apple Silicon
2. GPU must have active allocations
3. Check GPU panel is enabled

## Related Pages

- [Panel-CPU](Panel-CPU.md) - CPU monitoring
- [Panel-GPU](Panel-GPU.md) - GPU memory details
- [Apple Silicon](Apple-Silicon.md) - Unified memory

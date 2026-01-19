# CPU Panel

Comprehensive CPU monitoring with Apple Silicon optimizations.

## Overview

The CPU panel displays processor utilization, temperature, frequency, and power metrics with support for Apple Silicon's heterogeneous core architecture.

```mermaid
graph TB
    subgraph "CPU Panel Components"
        Graph["CPU Usage Graph"]
        Cores["Per-Core Meters"]
        Info["CPU Info Display"]
        Temp["Temperature"]
        Power["Power (Apple Silicon)"]
    end
```

## Displayed Metrics

### CPU Utilization

| Metric | Description |
|--------|-------------|
| Total % | Overall CPU utilization |
| User % | User-space processes |
| System % | Kernel operations |
| Nice % | Low-priority processes |
| Idle % | Unused CPU time |
| IOWait % | Waiting for I/O |

### Per-Core Display

Apple Silicon cores are categorized:

| Core Type | Description |
|-----------|-------------|
| P-cores | Performance cores (high power) |
| E-cores | Efficiency cores (low power) |

The panel shows individual utilization for each core with color-coded bars.

### Temperature

| Metric | Description |
|--------|-------------|
| Current | Current CPU temperature |
| Max | Maximum observed temperature |

Temperature colors indicate thermal state:
- Green: Cool (< 50C)
- Yellow: Warm (50-70C)
- Orange: Hot (70-85C)
- Red: Critical (> 85C)

### Frequency

| Metric | Description |
|--------|-------------|
| Current MHz | Current operating frequency |
| Max MHz | Maximum frequency capability |

### Load Average

| Period | Description |
|--------|-------------|
| 1 min | Short-term load |
| 5 min | Medium-term load |
| 15 min | Long-term load |

### System Uptime

Displays how long the system has been running.

### CPU Power (Apple Silicon)

| Metric | Description |
|--------|-------------|
| Current W | Instantaneous power draw |
| Average W | Rolling average power |
| Peak W | Maximum observed power |

## Configuration Options

### Graph Settings

| Option | Values | Description |
|--------|--------|-------------|
| `cpu_graph_upper` | stat name | Stat for upper graph half |
| `cpu_graph_lower` | stat name | Stat for lower graph half |
| `cpu_single_graph` | true/false | Disable split graph |
| `cpu_invert_lower` | true/false | Invert lower graph direction |

Available stats for graphs:
- `total`, `user`, `system`, `nice`
- `idle`, `iowait`, `irq`, `softirq`

### Display Options

| Option | Values | Description |
|--------|--------|-------------|
| `show_uptime` | true/false | Show system uptime |
| `check_temp` | true/false | Show CPU temperature |
| `show_cpu_watts` | true/false | Show CPU power (Apple Silicon) |
| `show_gpu_info` | Auto/On/Off | Show GPU in CPU box |

### Graph Symbols

| Option | Values |
|--------|--------|
| `graph_symbol_cpu` | braille, block, tty |

## Apple Silicon Features

### Core Detection

mbtop automatically detects Apple Silicon architecture:

```mermaid
flowchart LR
    A[Detect CPU] --> B{Apple Silicon?}
    B -->|Yes| C[Separate P/E cores]
    B -->|No| D[Standard core display]
    C --> E[Show core types]
```

### Supported Chips

| Chip | P-Cores | E-Cores | Detection |
|------|---------|---------|-----------|
| M1 | 4 | 4 | Automatic |
| M1 Pro | 6-8 | 2 | Automatic |
| M1 Max | 8 | 2 | Automatic |
| M1 Ultra | 16 | 4 | Automatic |
| M2 | 4 | 4 | Automatic |
| M2 Pro | 6-8 | 4 | Automatic |
| M2 Max | 8 | 4 | Automatic |
| M2 Ultra | 16 | 8 | Automatic |
| M3 | 4 | 4 | Automatic |
| M3 Pro | 5-6 | 6 | Automatic |
| M3 Max | 10-12 | 4 | Automatic |
| M4 | 4 | 6 | Automatic |
| M4 Pro | 10 | 4 | Automatic |
| M4 Max | 12 | 4 | Automatic |

### Power Monitoring

CPU power is read from IOReport Energy Model channels:
- Updates at collection interval
- 60-sample rolling average for smoothing
- Separate from GPU and ANE power

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `1` | Toggle CPU panel |
| `c` | Toggle per-core mode |

## Visual Elements

### Graph Types

**Braille Mode** (default):
- High resolution using Unicode braille characters
- 2x4 dots per character cell
- Smooth gradients

**Block Mode**:
- Uses block characters
- Better compatibility
- Lower resolution

**TTY Mode**:
- ASCII-only characters
- Maximum compatibility
- Basic visualization

### Color Gradients

The CPU graph uses a three-color gradient:
- `cpu_start`: Low utilization color
- `cpu_mid`: Medium utilization color
- `cpu_end`: High utilization color

## Troubleshooting

### Temperature Shows 0

1. Verify sensor access permissions
2. Check if running on Apple Silicon
3. Some VMs don't expose temperature sensors

### Power Shows 0

1. CPU power requires Apple Silicon
2. Check IOReport framework availability
3. May require elevated permissions

### Cores Not Detected Correctly

1. Check macOS version (12.0+ recommended)
2. Verify with: `sysctl hw.nperflevels`
3. Report issue with `sysctl -a | grep cpu` output

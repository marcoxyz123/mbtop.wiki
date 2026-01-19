# GPU Panel

Apple Silicon GPU monitoring with comprehensive metrics.

## Overview

The GPU panel provides real-time monitoring of Apple Silicon integrated graphics, including utilization, frequency, temperature, power, and memory usage.

```mermaid
graph TB
    subgraph "GPU Panel Components"
        Graph["GPU Utilization Graph"]
        Freq["Frequency Display"]
        Temp["Temperature"]
        Power["Power Consumption"]
        Mem["VRAM/Unified Memory"]
        Procs["Per-Process GPU Usage"]
    end
```

## Requirements

- Apple Silicon Mac (M1/M2/M3/M4 series)
- macOS 12.0 (Monterey) or later
- mbtop compiled with GPU_SUPPORT flag

## Displayed Metrics

### GPU Utilization

| Metric | Description |
|--------|-------------|
| GPU % | Overall GPU utilization (0-100%) |
| Graph | Historical utilization over time |

### Frequency

| Metric | Description |
|--------|-------------|
| Current MHz | Current GPU frequency |
| Max MHz | Maximum achievable frequency |

Frequency is read from the IORegistry DVFS (Dynamic Voltage and Frequency Scaling) table.

### Temperature

| Metric | Description |
|--------|-------------|
| GPU Temp | Current GPU temperature in Celsius |

### Power Consumption

| Metric | Description |
|--------|-------------|
| Current W | Instantaneous GPU power |
| Average W | Rolling average (60 samples) |
| Peak W | Maximum observed power |

### GPU Memory (Unified Memory)

| Metric | Description |
|--------|-------------|
| Used | GPU-allocated unified memory |
| Total | Total available GPU memory |

Note: On Apple Silicon, GPU memory is part of the unified memory architecture shared with CPU.

### Per-Process GPU Usage

When enabled, shows GPU utilization per process:

| Metric | Description |
|--------|-------------|
| GPU % | Process GPU utilization |
| GPU Time | Total GPU time (nanoseconds) |

## Configuration Options

### Display Options

| Option | Values | Description |
|--------|--------|-------------|
| `proc_gpu` | true/false | Show GPU column in process list |
| `proc_gpu_graphs` | true/false | Show per-process GPU graphs |

### Graph Settings

| Option | Values |
|--------|--------|
| `graph_symbol_gpu` | braille, block, tty |

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `0` | Toggle GPU panel |
| `6` | Toggle ANE split view |
| `V` | Toggle VRAM display (in memory panel) |

## GPU Core Counts

| Chip | GPU Cores |
|------|-----------|
| M1 | 7-8 |
| M1 Pro | 14-16 |
| M1 Max | 24-32 |
| M1 Ultra | 48-64 |
| M2 | 8-10 |
| M2 Pro | 16-19 |
| M2 Max | 30-38 |
| M2 Ultra | 60-76 |
| M3 | 8-10 |
| M3 Pro | 14-18 |
| M3 Max | 30-40 |
| M4 | 10 |
| M4 Pro | 16-20 |
| M4 Max | 40 |

## Technical Implementation

### Data Collection

```mermaid
flowchart LR
    A[IOReport] --> B[H11GPU Group]
    B --> C[GPU Stats]
    A --> D[Energy Model]
    D --> E[GPU Power]
    F[IORegistry] --> G[AGXAccelerator]
    G --> H[Memory Stats]
```

### IOReport Channels

- **Group**: "H11GPU"
- **Subgroup**: "H11GPU Utilization"
- **Channel**: GPU activity percentage

### Power Collection

- **Group**: "Energy Model"
- **Subgroup**: "GPU" channels
- Energy converted to watts: joules / elapsed_seconds

### Memory Collection

- **IORegistry Path**: AGXAccelerator
- **Key**: PerformanceStatistics
- Reports allocated unified memory

## ANE Split View

Press `6` to split the GPU graph into separate GPU and ANE displays:

```
+------------------+------------------+
|   GPU Graph      |   ANE Graph      |
|   (Utilization)  |   (Activity)     |
+------------------+------------------+
```

This helps visualize when workloads are using the Neural Engine vs GPU.

## Troubleshooting

### GPU Panel Not Available

1. Verify Apple Silicon Mac:
   ```bash
   sysctl -n machdep.cpu.brand_string
   ```

2. Check GPU support compiled:
   ```bash
   mbtop --version
   ```

3. Verify macOS version:
   ```bash
   sw_vers -productVersion
   ```

### GPU Metrics Show 0

1. IOReport framework may not be loaded
2. Check for permission issues
3. Some metrics require activity to register

### Per-Process GPU Not Showing

1. Enable in options: `proc_gpu = true`
2. Requires Apple Silicon
3. Only shows for processes actively using GPU

## Related Pages

- [Apple Silicon Features](Apple-Silicon.md)
- [GPU Monitoring](GPU-Monitoring.md)
- [Neural Engine](Neural-Engine.md)
- [Power Panel](Panel-PWR.md)

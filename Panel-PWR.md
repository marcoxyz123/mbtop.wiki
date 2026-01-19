# Power Panel

Real-time power consumption tracking for Apple Silicon.

## Overview

The Power (PWR) panel displays detailed power metrics for CPU, GPU, and Neural Engine on Apple Silicon Macs, enabling power efficiency analysis and thermal monitoring.

```mermaid
graph TB
    subgraph "Power Panel Components"
        CPU_Power["CPU Power Graph"]
        GPU_Power["GPU Power Graph"]
        ANE_Power["ANE Power Graph"]
        Temps["Temperature Display"]
        Fans["Fan Speed"]
    end
```

## Requirements

- Apple Silicon Mac (M1/M2/M3/M4 series)
- macOS 12.0 (Monterey) or later
- mbtop compiled with GPU_SUPPORT flag

## Displayed Metrics

### CPU Power

| Metric | Description |
|--------|-------------|
| Current W | Instantaneous CPU power draw |
| Average W | Rolling average (60 samples) |
| Peak W | Maximum observed since start |
| Graph | Historical power over time |

### GPU Power

| Metric | Description |
|--------|-------------|
| Current W | Instantaneous GPU power draw |
| Average W | Rolling average (60 samples) |
| Peak W | Maximum observed since start |
| Graph | Historical power over time |

### ANE Power

| Metric | Description |
|--------|-------------|
| Current W | Neural Engine power draw |
| Average W | Rolling average (60 samples) |
| Peak W | Maximum observed since start |
| Graph | Historical power over time |

### Temperature

| Metric | Description |
|--------|-------------|
| CPU Temp | CPU package temperature (C) |
| GPU Temp | GPU temperature (C) |

### Fan Speed

| Metric | Description |
|--------|-------------|
| RPM | Average fan speed across all fans |
| Fan Count | Number of detected fans |

## Power Ranges

Typical power consumption by chip:

| Chip | CPU Max | GPU Max | Total Max |
|------|---------|---------|-----------|
| M1 | ~15W | ~15W | ~30W |
| M1 Pro | ~30W | ~25W | ~55W |
| M1 Max | ~40W | ~40W | ~80W |
| M2 | ~15W | ~15W | ~30W |
| M2 Pro | ~30W | ~25W | ~55W |
| M2 Max | ~40W | ~50W | ~90W |
| M3 | ~15W | ~15W | ~30W |
| M3 Pro | ~30W | ~30W | ~60W |
| M3 Max | ~45W | ~55W | ~100W |
| M4 | ~15W | ~15W | ~30W |
| M4 Pro | ~35W | ~35W | ~70W |
| M4 Max | ~50W | ~60W | ~110W |

Note: Values are approximate and vary with workload and thermal conditions.

## Configuration Options

| Option | Values | Description |
|--------|--------|-------------|
| `show_power_stats` | true/false | Enable power monitoring |
| `pwr_bottom` | true/false | Show power box at bottom |
| `graph_symbol_pwr` | braille/block/tty | Graph symbol style |

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `7` | Toggle Power panel |
| `6` | Toggle ANE split view |

## Visual Display

### Graph Layout

```
+--------------------+
|  CPU Power  [Graph]|  12.5W avg / 18.2W peak
+--------------------+
|  GPU Power  [Graph]|   8.3W avg / 22.1W peak
+--------------------+
|  ANE Power  [Graph]|   0.5W avg /  2.1W peak
+--------------------+
|  CPU: 52C  GPU: 48C  Fan: 1850 RPM
+--------------------+
```

### Split View (Key 6)

When split view is enabled, GPU and ANE graphs are displayed separately for detailed analysis:

```
+----------+----------+
| GPU Graph| ANE Graph|
+----------+----------+
```

## Technical Implementation

### Data Collection

```mermaid
flowchart LR
    A[IOReport] --> B[Energy Model]
    B --> C[CPU Energy]
    B --> D[GPU Energy]
    B --> E[ANE Energy]
    C --> F[Calculate Watts]
    D --> F
    E --> F
    F --> G[Display]
```

### Power Calculation

Energy is collected as joules over time intervals:

```
Power (W) = Energy (J) / Time (s)
```

### Averaging

- 60-sample rolling average for stable readings
- Updates at collection interval (default: 1 second)
- Peak tracking since application start

### SMC Interface

Temperature and fan data collected via System Management Controller:
- CPU temperature from thermal sensors
- GPU temperature from IOReport or SMC
- Fan RPM averaged across all fans

## Thread Safety

Power metrics use atomic variables for thread-safe access:

```cpp
atomic<double> cpuPower;
atomic<double> gpuPower;
atomic<double> anePower;
atomic<long long> cpuTemp;
atomic<long long> gpuTemp;
atomic<long long> fanRpm;
```

## Use Cases

### Power Efficiency Analysis

Monitor power consumption during different workloads:
- Idle power draw
- Web browsing
- Video playback
- Development work
- Rendering/compilation

### Thermal Management

Track temperatures to:
- Identify thermal throttling
- Monitor fan response
- Optimize workstation cooling

### Battery Life Estimation

Use power metrics to estimate battery impact:
- Identify power-hungry applications
- Optimize background processes
- Compare efficiency of different workflows

## Troubleshooting

### Power Values Show 0

1. Verify Apple Silicon Mac
2. Check IOReport availability
3. May require some system activity

### Temperature Not Updating

1. Check SMC access
2. Verify macOS version compatibility
3. Some sensors may have read delays

### Fan Speed Missing

1. Not all Macs have fans (MacBook Air)
2. Fan may be stopped (low load)
3. SMC query may require permissions

## Related Pages

- [Apple Silicon Features](Apple-Silicon.md)
- [GPU Panel](Panel-GPU.md)
- [Neural Engine](Neural-Engine.md)
- [Power Management](Power-Management.md)

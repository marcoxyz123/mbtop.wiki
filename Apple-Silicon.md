# Apple Silicon Features

Comprehensive guide to mbtop's Apple Silicon-specific capabilities.

## Overview

mbtop provides extensive support for Apple Silicon Macs (M1/M2/M3/M4 series), offering metrics and features not available in other system monitors.

```mermaid
graph TB
    subgraph "Apple Silicon Architecture"
        CPU["CPU Cores<br>P-Cores + E-Cores"]
        GPU["Integrated GPU<br>Up to 40 cores"]
        ANE["Neural Engine<br>Up to 16 cores"]
        UMA["Unified Memory<br>Shared by all"]
    end

    subgraph "mbtop Monitoring"
        CPU_Mon["CPU Panel"]
        GPU_Mon["GPU Panel"]
        PWR_Mon["Power Panel"]
        MEM_Mon["Memory Panel"]
        PROC_Mon["Process GPU"]
    end

    CPU --> CPU_Mon
    GPU --> GPU_Mon
    GPU --> PROC_Mon
    ANE --> PWR_Mon
    UMA --> MEM_Mon
```

## Supported Chips

### M1 Series

| Chip | CPU Cores | GPU Cores | Neural Engine | Max Memory |
|------|-----------|-----------|---------------|------------|
| M1 | 8 (4P+4E) | 7-8 | 16 | 16 GB |
| M1 Pro | 8-10 (6-8P+2E) | 14-16 | 16 | 32 GB |
| M1 Max | 10 (8P+2E) | 24-32 | 16 | 64 GB |
| M1 Ultra | 20 (16P+4E) | 48-64 | 32 | 128 GB |

### M2 Series

| Chip | CPU Cores | GPU Cores | Neural Engine | Max Memory |
|------|-----------|-----------|---------------|------------|
| M2 | 8 (4P+4E) | 8-10 | 16 | 24 GB |
| M2 Pro | 10-12 (6-8P+4E) | 16-19 | 16 | 32 GB |
| M2 Max | 12 (8P+4E) | 30-38 | 16 | 96 GB |
| M2 Ultra | 24 (16P+8E) | 60-76 | 32 | 192 GB |

### M3 Series

| Chip | CPU Cores | GPU Cores | Neural Engine | Max Memory |
|------|-----------|-----------|---------------|------------|
| M3 | 8 (4P+4E) | 8-10 | 16 | 24 GB |
| M3 Pro | 11-12 (5-6P+6E) | 14-18 | 16 | 36 GB |
| M3 Max | 14-16 (10-12P+4E) | 30-40 | 16 | 128 GB |

### M4 Series

| Chip | CPU Cores | GPU Cores | Neural Engine | Max Memory |
|------|-----------|-----------|---------------|------------|
| M4 | 10 (4P+6E) | 10 | 16 | 32 GB |
| M4 Pro | 14 (10P+4E) | 16-20 | 16 | 64 GB |
| M4 Max | 16 (12P+4E) | 40 | 16 | 128 GB |

## Exclusive Features

### 1. Per-Core Type Monitoring

mbtop distinguishes between Performance and Efficiency cores:

```
P-Cores (Performance)
├─ Core 0: [========    ] 75%
├─ Core 1: [======      ] 60%
├─ Core 2: [=====       ] 50%
└─ Core 3: [====        ] 40%

E-Cores (Efficiency)
├─ Core 4: [==          ] 20%
├─ Core 5: [=           ] 10%
├─ Core 6: [=           ] 10%
└─ Core 7: [            ]  5%
```

### 2. GPU Monitoring

Real-time GPU metrics:
- Utilization percentage
- Current/maximum frequency
- Temperature
- Power consumption
- Unified memory usage

### 3. Neural Engine Tracking

ANE (Apple Neural Engine) monitoring:
- Activity (commands/second)
- Power consumption
- Split view visualization

### 4. Power Management

Detailed power breakdown:
- CPU power (watts)
- GPU power (watts)
- ANE power (watts)
- Per-component averages and peaks

### 5. Per-Process GPU Usage

Track which processes use the GPU:
- GPU utilization per process
- GPU time tracking
- Per-process GPU graphs

### 6. Unified Memory Visualization

Monitor the shared memory pool:
- CPU allocation
- GPU allocation (VRAM)
- Total available

## Detection Methods

### Chip Detection

```bash
sysctl -n machdep.cpu.brand_string
# Returns: "Apple M1", "Apple M2 Pro", etc.
```

### Core Count Detection

```bash
# Total cores
sysctl -n hw.logicalcpu

# P-cores (Performance)
sysctl -n hw.perflevel0.logicalcpu

# E-cores (Efficiency)
sysctl -n hw.perflevel1.logicalcpu
```

### GPU Detection

```bash
# Check for Apple Silicon GPU
sysctl -n machdep.cpu.brand_string | grep -q "Apple"
```

## Data Collection Architecture

```mermaid
flowchart TB
    subgraph "System Interfaces"
        IOReport["IOReport Framework"]
        IORegistry["IORegistry"]
        SMC["SMC (System Management)"]
        Sysctl["sysctl API"]
        Mach["Mach APIs"]
    end

    subgraph "Metrics Collection"
        Power["Power Metrics"]
        GPU["GPU Metrics"]
        ANE["ANE Metrics"]
        Temp["Temperature"]
        CPU["CPU Metrics"]
    end

    IOReport --> Power
    IOReport --> GPU
    IOReport --> ANE
    SMC --> Temp
    Sysctl --> CPU
    IORegistry --> GPU
    Mach --> CPU
```

### IOReport Framework

Provides low-overhead access to:
- Energy Model (power consumption)
- H11GPU (GPU utilization)
- H11ANE (Neural Engine activity)

### IORegistry

Provides:
- GPU frequency tables
- Memory allocation statistics
- Per-process GPU usage

### SMC Interface

Provides:
- Temperature sensors
- Fan speed and count
- Thermal state

## Configuration

### Enable GPU Panel

Press `0` or set in config:
```
shown_boxes = "cpu gpu mem net proc"
```

### Enable Power Panel

Press `7` or set in config:
```
shown_boxes = "cpu gpu pwr mem net proc"
```

### Enable Per-Process GPU

```
proc_gpu = true
proc_gpu_graphs = true
```

### Enable ANE Split View

Press `6` to toggle split GPU/ANE graphs.

## Troubleshooting

### GPU Features Not Available

1. Verify Apple Silicon:
   ```bash
   sysctl -n machdep.cpu.brand_string
   ```

2. Check mbtop version:
   ```bash
   mbtop --version
   # Should show GPU support
   ```

3. Verify macOS version (12.0+ required):
   ```bash
   sw_vers -productVersion
   ```

### Power Metrics Show 0

1. IOReport may need activity to register
2. Try running a workload
3. Check for permission issues

### Temperature Sensors Missing

1. SMC access may be restricted
2. Some sensors have read delays
3. Virtual machines don't expose sensors

### Core Detection Wrong

1. Report with system info:
   ```bash
   sysctl -a | grep -E "(cpu|perflevel)"
   ```
2. Check macOS updates

## Performance Impact

mbtop is designed for minimal overhead on Apple Silicon:

| Metric | Impact |
|--------|--------|
| CPU Usage | < 1% typical |
| Memory | ~20-30 MB |
| Power | < 0.5W additional |
| Collection Interval | 1 second default |

IOReport provides efficient, low-overhead access to system metrics without polling.

## Related Pages

- [GPU Panel](Panel-GPU.md) - GPU monitoring details
- [Power Panel](Panel-PWR.md) - Power consumption
- [Neural Engine](Neural-Engine.md) - ANE monitoring
- [GPU Monitoring](GPU-Monitoring.md) - Detailed GPU info
- [Power Management](Power-Management.md) - Efficiency tracking

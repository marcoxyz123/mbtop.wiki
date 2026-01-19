# GPU Monitoring

Detailed guide to GPU metrics collection and interpretation on Apple Silicon.

## Overview

mbtop provides comprehensive GPU monitoring for Apple Silicon's integrated graphics, using the IOReport framework for low-overhead, high-precision metrics.

```mermaid
flowchart LR
    subgraph "Data Sources"
        IOReport["IOReport<br>H11GPU Group"]
        IORegistry["IORegistry<br>AGXAccelerator"]
        Energy["Energy Model<br>GPU Power"]
    end

    subgraph "Metrics"
        Util["Utilization %"]
        Freq["Frequency MHz"]
        Mem["Memory MB"]
        Power["Power W"]
        Proc["Per-Process"]
    end

    IOReport --> Util
    IORegistry --> Freq
    IORegistry --> Mem
    Energy --> Power
    IORegistry --> Proc
```

## GPU Metrics

### Utilization

**What it measures**: Percentage of GPU compute units actively processing.

**Range**: 0-100%

**Interpretation**:
- 0%: GPU idle
- 1-50%: Light workload (UI, video)
- 50-80%: Moderate load (gaming, rendering)
- 80-100%: Heavy load (ML training, complex rendering)

### Frequency

**What it measures**: Current GPU clock speed in MHz.

**Range**: Varies by chip (400-1400 MHz typical)

**Key values**:
- Minimum: Power-saving state
- Current: Active frequency
- Maximum: Full performance

Frequency is dynamically adjusted by DVFS (Dynamic Voltage and Frequency Scaling).

### Temperature

**What it measures**: GPU die temperature in Celsius.

**Range**: 20-100C

**Interpretation**:
| Range | State | Action |
|-------|-------|--------|
| < 50C | Cool | Normal operation |
| 50-70C | Warm | Expected under load |
| 70-85C | Hot | Performance may be throttled |
| > 85C | Critical | Thermal throttling active |

### Power

**What it measures**: GPU power consumption in watts.

**Typical ranges by chip**:

| Chip Type | Idle | Light | Heavy |
|-----------|------|-------|-------|
| M1 | 0.5W | 5W | 15W |
| M1 Max | 1W | 10W | 40W |
| M2 | 0.5W | 5W | 15W |
| M2 Max | 1W | 12W | 50W |
| M3 | 0.5W | 5W | 15W |
| M3 Max | 1W | 15W | 55W |
| M4 | 0.5W | 5W | 15W |
| M4 Max | 1W | 15W | 60W |

### GPU Memory (VRAM)

**What it measures**: Unified memory allocated for GPU operations.

**Note**: On Apple Silicon, there is no dedicated VRAM. GPU memory comes from the unified memory pool shared with CPU.

**Components**:
- Framebuffers
- Textures
- Compute buffers
- Metal resources

## Per-Process GPU Tracking

### Available Metrics

| Metric | Description |
|--------|-------------|
| GPU % | Current utilization by process |
| GPU Time | Cumulative GPU time (nanoseconds) |

### Enabling Per-Process GPU

1. Via menu: Options > proc_gpu > true
2. Via config: `proc_gpu = true`
3. Optional graphs: `proc_gpu_graphs = true`

### Common GPU-Using Processes

| Process | Typical Usage |
|---------|---------------|
| WindowServer | UI rendering |
| Safari | Web GPU |
| Photos | ML processing |
| Final Cut Pro | Video rendering |
| Xcode | Metal debugging |

## Technical Implementation

### IOReport Channels

```
Group: "H11GPU"
├─ Subgroup: "H11GPU Utilization"
│  └─ Channel: GPU activity
└─ Subgroup: "H11GPU Events"
   └─ Channel: Command completion
```

### Power Collection

```
Group: "Energy Model"
└─ Subgroup: "GPU*"
   └─ Channels: Energy (Joules)
```

Power calculation:
```
Power (W) = Energy (J) / Time (s)
```

### Frequency Table

Read from IORegistry:
```
Path: IOService:/AppleARMPE/arm-io/AGX*/AGXAccelerator*
Key: voltage-states9
Format: Array of frequency/voltage pairs
```

### Memory Tracking

```
Path: IOService:/AppleARMPE/arm-io/AGX*/AGXAccelerator*
Key: PerformanceStatistics
Contains: Allocated memory, process GPU usage
```

## Graph Interpretation

### Utilization Graph

```
100% |████████████████████|
 75% |███████████████     |
 50% |██████████          |
 25% |█████               |
  0% |                    |
     +--------------------+
     Time →
```

**Patterns**:
- Spiky: Burst workloads (UI, video)
- Sustained high: Continuous rendering
- Gradual increase: Memory pressure

### Power Graph

```
50W |████████████████████|
40W |███████████████     | Peak
30W |██████████          |
20W |█████               | Average
10W |██                  |
 0W |                    | Idle
    +--------------------+
    Time →
```

## ANE Split View

Press `6` to split GPU and ANE graphs:

```
+------------------+------------------+
|   GPU Graph      |   ANE Graph      |
| [Utilization]    | [Activity C/s]   |
+------------------+------------------+
```

Useful for:
- Identifying ML workloads (ANE active)
- Distinguishing GPU vs ML processing
- Power optimization analysis

## Troubleshooting

### GPU Utilization Shows 0%

**Possible causes**:
1. No GPU workload active
2. IOReport not initialized
3. Permission issues

**Solutions**:
1. Run a GPU workload to verify
2. Restart mbtop
3. Check console for errors

### Frequency Stuck at Minimum

**Possible causes**:
1. No GPU demand
2. Thermal throttling
3. Power limit reached

**Solutions**:
1. Check temperature
2. Improve cooling
3. Reduce other workloads

### Memory Usage Higher Than Expected

**Possible causes**:
1. Multiple GPU processes
2. Large framebuffers
3. Memory leaks in applications

**Solutions**:
1. Check per-process GPU usage
2. Close unused GPU applications
3. Report app memory leaks

### Per-Process GPU Not Working

**Requirements**:
1. Apple Silicon Mac
2. `proc_gpu = true` in config
3. Processes actively using GPU

## Best Practices

### Monitoring Workloads

1. **Establish baseline**: Note idle metrics
2. **Load testing**: Monitor under typical workload
3. **Peak analysis**: Identify maximum utilization

### Power Optimization

1. Watch for sustained high GPU power
2. Correlate with application usage
3. Consider reducing quality settings

### Thermal Management

1. Monitor temperature trends
2. Watch for throttling (frequency drops)
3. Ensure adequate ventilation

## Related Pages

- [GPU Panel](Panel-GPU.md) - Panel overview
- [Apple Silicon](Apple-Silicon.md) - Platform features
- [Neural Engine](Neural-Engine.md) - ANE details
- [Power Management](Power-Management.md) - Efficiency

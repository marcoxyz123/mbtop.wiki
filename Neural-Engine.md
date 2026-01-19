# Neural Engine

Apple Neural Engine (ANE) monitoring and analysis.

## Overview

The Apple Neural Engine is a dedicated machine learning accelerator in Apple Silicon chips. mbtop provides real-time monitoring of ANE activity and power consumption.

```mermaid
graph TB
    subgraph "Apple Silicon"
        CPU["CPU Cores"]
        GPU["GPU Cores"]
        ANE["Neural Engine<br>16 Cores"]
    end

    subgraph "ML Frameworks"
        CoreML["Core ML"]
        CreateML["Create ML"]
        BNNS["BNNS"]
        MPSGraph["MPS Graph"]
    end

    CoreML --> ANE
    CreateML --> ANE
    BNNS --> ANE
    MPSGraph --> ANE
```

## Neural Engine Specifications

### By Chip Generation

| Chip | ANE Cores | Performance | Features |
|------|-----------|-------------|----------|
| M1 | 16 | 11 TOPS | Neural Network inference |
| M1 Ultra | 32 | 22 TOPS | Dual fused ANE |
| M2 | 16 | 15.8 TOPS | Enhanced efficiency |
| M2 Ultra | 32 | 31.6 TOPS | Dual fused ANE |
| M3 | 16 | 18 TOPS | Dynamic caching |
| M4 | 16 | 38 TOPS | Enhanced throughput |

TOPS = Trillion Operations Per Second

## Monitored Metrics

### Activity

**Metric**: Commands per second (C/s)

**What it measures**: Number of ANE command completions per second.

**Interpretation**:
- 0 C/s: ANE idle
- Low C/s: Light ML inference
- High C/s: Heavy ML workload

**Source**: IOReport "H11ANE" group, "ANECPU Commands Sent" channel

### Power

**Metric**: Watts (W)

**What it measures**: ANE power consumption.

**Typical ranges**:
| State | Power |
|-------|-------|
| Idle | ~0W |
| Light inference | 0.5-2W |
| Heavy inference | 2-5W |
| Maximum | 5-8W |

**Source**: IOReport "Energy Model", ANE channels

## Display Modes

### Combined Mode (Default)

ANE metrics shown with GPU in power panel:
```
+------------------+
| GPU:  15.2W      |
| ANE:   2.1W      |
| Total: 17.3W     |
+------------------+
```

### Split Mode (Key 6)

Separate graphs for GPU and ANE:
```
+----------+----------+
| GPU      | ANE      |
| [Graph]  | [Graph]  |
| 45%      | 1250 C/s |
+----------+----------+
```

Press `6` to toggle split view.

## Technical Implementation

### IOReport Configuration

```
Group: "H11ANE"
├─ Subgroup: "H11ANE Events"
│  └─ Channel: "ANECPU Commands Sent"
└─ Subgroup: "ANE" (Energy Model)
   └─ Channels: Energy consumption
```

### Data Collection

```cpp
// Activity tracking
atomic<double> aneActivity;     // Commands/sec
atomic<double> aneActivityPeak; // Peak activity

// Power tracking
atomic<double> anePower;        // Current watts
atomic<double> anePowerAvg;     // Average watts
atomic<double> anePowerPeak;    // Peak watts
```

### Calculation

Activity:
```
Activity (C/s) = command_delta / time_delta
```

Power:
```
Power (W) = energy_delta (J) / time_delta (s)
```

## Common ANE Workloads

### System Processes

| Process | Usage |
|---------|-------|
| Photos | Image analysis, face recognition |
| Siri | Voice recognition |
| Spotlight | Content indexing |
| Vision | Text recognition, object detection |

### Applications

| Application | Usage |
|-------------|-------|
| Final Cut Pro | Smart Conform, scene detection |
| Pixelmator Pro | ML-powered editing |
| djay | Neural Mix |
| Shazam | Audio recognition |

### Development

| Framework | Usage |
|-----------|-------|
| Core ML | Model inference |
| Create ML | Model training |
| Vision | Image analysis |
| Natural Language | Text processing |

## Interpreting ANE Activity

### Activity Patterns

**Burst Pattern**:
```
    ████
   █    █
  █      █
 █        █
```
Single inference requests (photo analysis)

**Sustained Pattern**:
```
████████████████████
```
Continuous inference (video processing, live transcription)

**Periodic Pattern**:
```
  ██    ██    ██
```
Background tasks (indexing, scheduled ML)

### Power vs Activity

| Activity | Power | Interpretation |
|----------|-------|----------------|
| Low | Low | Idle or light use |
| High | Low | Efficient inference |
| Low | High | Power leak (rare) |
| High | High | Heavy ML workload |

## Configuration

### Enable ANE Monitoring

ANE metrics are shown in the Power panel:
1. Press `7` to enable Power panel
2. ANE power is displayed automatically

### Enable Split View

Press `6` to toggle GPU/ANE split graphs.

### Via Config File

```
shown_boxes = "cpu gpu pwr mem net proc"
```

## Troubleshooting

### ANE Activity Shows 0

**Possible causes**:
1. No ML workloads running
2. Workload running on GPU instead
3. Core ML compiled for CPU/GPU

**Verification**:
1. Run an ML-enabled app (Photos, search)
2. Check Activity Monitor for GPU vs ANE

### ANE Power Very Low

**Possible causes**:
1. ANE is very power-efficient
2. Workload is CPU/GPU bound
3. Model not ANE-compatible

**Note**: 0.5-2W is normal for light inference

### Inconsistent Readings

**Possible causes**:
1. Bursty workloads
2. Collection interval too long
3. Competing processes

**Solutions**:
1. Use longer observation periods
2. Decrease update interval
3. Check for background ML tasks

## ANE vs GPU for ML

### When ANE is Used

- Models compiled for ANE
- Inference (not training)
- Supported operations
- Core ML framework

### When GPU is Used

- Training workloads
- Unsupported ANE operations
- Metal Compute shaders
- Custom ML implementations

### Performance Comparison

| Aspect | ANE | GPU |
|--------|-----|-----|
| Inference | Fastest | Fast |
| Training | Limited | Full support |
| Power | Very efficient | Higher |
| Flexibility | Limited ops | Full compute |

## Developer Notes

### Checking ANE Compatibility

Use Core ML tools to verify model ANE support:

```bash
coremltools.utils.predict_plan(model)
```

### Forcing ANE Execution

In Core ML:
```swift
let config = MLModelConfiguration()
config.computeUnits = .cpuAndNeuralEngine
```

## Related Pages

- [Apple Silicon](Apple-Silicon.md) - Platform overview
- [GPU Monitoring](GPU-Monitoring.md) - GPU details
- [Power Panel](Panel-PWR.md) - Power metrics
- [Power Management](Power-Management.md) - Efficiency

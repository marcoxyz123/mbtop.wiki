# Power Management

Power efficiency tracking and optimization on Apple Silicon.

## Overview

mbtop provides detailed power metrics for Apple Silicon, enabling analysis of power consumption across CPU, GPU, and Neural Engine components.

```mermaid
graph TB
    subgraph "Power Domains"
        CPU_Power["CPU Power"]
        GPU_Power["GPU Power"]
        ANE_Power["ANE Power"]
    end

    subgraph "Metrics"
        Current["Current (W)"]
        Average["Average (W)"]
        Peak["Peak (W)"]
    end

    subgraph "Factors"
        Freq["Frequency"]
        Load["Utilization"]
        Temp["Temperature"]
    end

    CPU_Power --> Current
    GPU_Power --> Average
    ANE_Power --> Peak

    Freq --> CPU_Power
    Load --> GPU_Power
    Temp --> ANE_Power
```

## Power Metrics

### CPU Power

| Metric | Description |
|--------|-------------|
| Current | Instantaneous CPU power draw |
| Average | Rolling 60-sample average |
| Peak | Maximum observed since start |

### GPU Power

| Metric | Description |
|--------|-------------|
| Current | Instantaneous GPU power draw |
| Average | Rolling 60-sample average |
| Peak | Maximum observed since start |

### ANE Power

| Metric | Description |
|--------|-------------|
| Current | Neural Engine power draw |
| Average | Rolling 60-sample average |
| Peak | Maximum observed since start |

### Total System Power

Sum of CPU + GPU + ANE power. Note: This doesn't include display, SSD, or other components.

## Typical Power Profiles

### By Chip (Maximum TDP)

| Chip | CPU Max | GPU Max | Total Max |
|------|---------|---------|-----------|
| M1 | 15W | 15W | 30W |
| M1 Pro | 30W | 25W | 55W |
| M1 Max | 40W | 40W | 80W |
| M2 | 15W | 15W | 30W |
| M2 Pro | 30W | 25W | 55W |
| M2 Max | 40W | 50W | 90W |
| M3 | 15W | 15W | 30W |
| M3 Max | 45W | 55W | 100W |
| M4 | 15W | 15W | 30W |
| M4 Max | 50W | 60W | 110W |

### By Workload

| Workload | CPU | GPU | ANE | Total |
|----------|-----|-----|-----|-------|
| Idle | 0.5W | 0.2W | 0W | ~1W |
| Web browsing | 2-5W | 1-3W | 0W | 3-8W |
| Video playback | 1-2W | 2-4W | 0W | 3-6W |
| Office work | 3-6W | 1-2W | 0W | 4-8W |
| Photo editing | 5-10W | 5-15W | 1-3W | 11-28W |
| Video rendering | 15-30W | 20-50W | 0-2W | 35-80W |
| ML inference | 2-5W | 0-5W | 2-5W | 4-15W |

## Power Efficiency Analysis

### Efficiency Metrics

```
Performance/Watt = Work Done / Power Consumed
```

### Comparing Workloads

Use mbtop to:
1. Establish idle baseline
2. Run workload
3. Note peak and average power
4. Calculate efficiency

### Example Analysis

```
Task: Video export
Duration: 10 minutes
Average Power: 45W
Energy Used: 45W × 0.167h = 7.5Wh

Optimized settings:
Duration: 12 minutes
Average Power: 30W
Energy Used: 30W × 0.2h = 6Wh
Savings: 20% energy reduction
```

## Battery Impact

### Estimating Battery Life

```
Battery Life (hours) = Battery Capacity (Wh) / Average Power (W)
```

### Example

MacBook Pro 14" with 70Wh battery:
- Idle (3W): ~23 hours
- Light work (10W): ~7 hours
- Heavy work (45W): ~1.5 hours

### Power States

| State | Power | Description |
|-------|-------|-------------|
| Idle | 1-3W | Display on, no activity |
| Light | 5-10W | Basic tasks |
| Moderate | 10-25W | Mixed workload |
| Heavy | 25-50W | Continuous processing |
| Maximum | 50-110W | All-out performance |

## Optimization Strategies

### Reducing CPU Power

1. **Close background apps**: Check process list
2. **Reduce update frequency**: mbtop settings
3. **Use efficiency cores**: Let scheduler manage
4. **Lower quality settings**: In demanding apps

### Reducing GPU Power

1. **Close GPU-heavy apps**: Games, 3D apps
2. **Use ProMotion adaptive**: System settings
3. **Reduce display brightness**: Major power saver
4. **Disable animations**: Accessibility settings

### Maximizing ANE Efficiency

1. **Use Core ML apps**: ANE is very efficient
2. **Batch ML tasks**: Reduces wake/sleep cycles
3. **Prefer on-device ML**: Avoids network power

## Thermal Management

### Temperature vs Power

As temperature increases, power efficiency decreases:

```
Temp   | Efficiency
< 50C  | 100% (optimal)
50-70C | 95%
70-85C | 85%
> 85C  | Throttled
```

### Throttling Detection

Watch for:
1. Frequency drops at high temperature
2. Power reduction despite demand
3. Fan speed increases

### Cooling Tips

1. Ensure adequate ventilation
2. Clean air vents regularly
3. Use laptop stands
4. Avoid soft surfaces

## Monitoring Best Practices

### Establishing Baselines

1. Note idle power (screen on, no apps)
2. Note typical workload power
3. Note peak power under stress

### Identifying Power Hogs

1. Enable process GPU column
2. Sort by CPU % or GPU %
3. Check power panel correlation
4. Identify culprit processes

### Long-Term Tracking

1. Note power trends over time
2. Watch for degradation
3. Compare before/after updates

## Configuration

### Enable Power Panel

```
shown_boxes = "cpu gpu pwr mem net proc"
```

Or press `7` to toggle.

### Power Display Options

```
show_power_stats = true
pwr_bottom = false
graph_symbol_pwr = "braille"
```

## Troubleshooting

### Power Values Unrealistic

**Causes**:
- IOReport initialization delay
- Counter rollover
- Collection timing

**Solutions**:
- Wait for stabilization
- Restart mbtop
- Check system load

### High Idle Power

**Causes**:
- Background processes
- Wake events
- Spotlight indexing
- iCloud sync

**Solutions**:
- Check Activity Monitor
- Review startup items
- Wait for indexing to complete

### Sudden Power Spikes

**Causes**:
- App launching
- System updates
- Malware/cryptominer
- Hardware issue

**Solutions**:
- Check process list
- Review recent installs
- Scan for malware

## Related Pages

- [Apple Silicon](Apple-Silicon.md) - Platform overview
- [Power Panel](Panel-PWR.md) - Panel details
- [GPU Monitoring](GPU-Monitoring.md) - GPU power
- [Neural Engine](Neural-Engine.md) - ANE power

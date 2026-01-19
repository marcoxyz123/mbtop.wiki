# Network Panel

Network interface monitoring and bandwidth tracking.

## Overview

The Network (NET) panel displays real-time bandwidth usage, total traffic, and interface information for all active network interfaces.

```mermaid
graph TB
    subgraph "Network Panel Components"
        Download["Download Graph"]
        Upload["Upload Graph"]
        Stats["Bandwidth Stats"]
        Addresses["IP Addresses"]
        Interface["Interface Info"]
    end
```

## Displayed Metrics

### Bandwidth

| Metric | Description |
|--------|-------------|
| Download Speed | Current download rate (bytes/sec) |
| Upload Speed | Current upload rate (bytes/sec) |
| Peak Download | Maximum download speed observed |
| Peak Upload | Maximum upload speed observed |

### Traffic Totals

| Metric | Description |
|--------|-------------|
| Total Downloaded | Cumulative bytes received |
| Total Uploaded | Cumulative bytes transmitted |

### Interface Information

| Metric | Description |
|--------|-------------|
| Interface Name | Network interface identifier |
| IPv4 Address | IPv4 address assigned |
| IPv6 Address | IPv6 address assigned |
| Status | Connected/Disconnected |

## Common Interfaces

| Interface | Description |
|-----------|-------------|
| en0 | Primary Ethernet/WiFi |
| en1 | Secondary network |
| lo0 | Loopback (localhost) |
| bridge0 | Virtual bridge |
| utun* | VPN tunnels |
| awdl0 | Apple Wireless Direct Link |

## Configuration Options

| Option | Values | Description |
|--------|--------|-------------|
| `net_beside_mem` | true/false | Position beside memory panel |
| `graph_symbol_net` | braille/block/tty | Graph style |

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `3` | Toggle Network panel |
| `Tab` | Cycle through interfaces |
| `t` | Toggle throughput display |
| `i` | Toggle interface info |

## Visual Display

### Graph Layout

```
+---------------------------+
|     Download Graph        |
|  [====================]   |
|     125.3 MB/s            |
+---------------------------+
|     Upload Graph          |
|  [====                ]   |
|      12.1 MB/s            |
+---------------------------+
| en0: 192.168.1.100        |
| Total: 15.2 GB / 2.1 GB   |
+---------------------------+
```

### Auto-Scaling

Graphs automatically scale based on peak observed bandwidth:
- Scale increases when new peak is reached
- Provides relative view of current activity
- Peak displayed as reference

## Layout Options

### Stacked Layout

Network panel stacked below memory:

```
+------------------+
|    Memory        |
+------------------+
|    Network       |
+------------------+
```

### Beside Layout

Network panel beside memory:

```
+----------+----------+
|  Memory  | Network  |
+----------+----------+
```

Toggle with `3` key or `net_beside_mem` option.

## Technical Implementation

### Data Structure

```cpp
struct net_stat {
    uint64_t speed;     // Current speed (bytes/sec)
    uint64_t top;       // Peak speed observed
    uint64_t total;     // Total bytes transferred
    uint64_t last;      // Last sample value
    uint64_t offset;    // Offset for precision
    uint64_t rollover;  // Counter rollover handling
};

struct net_info {
    unordered_map<string, deque<long long>> bandwidth;
    unordered_map<string, net_stat> stat;
    string ipv4, ipv6;
    bool connected;
};
```

### Data Source

| Platform | Source |
|----------|--------|
| macOS | `getifaddrs()`, `if_data` |

### Bandwidth Calculation

```
Speed = (current_bytes - last_bytes) / time_interval
```

### Counter Rollover

Network counters can overflow. mbtop detects and handles rollovers:
- Tracks counter resets
- Maintains accurate totals
- Handles 32-bit and 64-bit counters

## Interface Selection

### Automatic Selection

mbtop automatically selects the primary active interface:
1. Prefers interfaces with IP addresses
2. Excludes loopback by default
3. Prioritizes connected interfaces

### Manual Selection

Press `Tab` to cycle through available interfaces.

## Units

Bandwidth displayed with automatic unit scaling:

| Unit | Range |
|------|-------|
| B/s | < 1 KB |
| KB/s | 1 KB - 1 MB |
| MB/s | 1 MB - 1 GB |
| GB/s | > 1 GB |

## Troubleshooting

### Interface Not Showing

1. Check interface is active:
   ```bash
   ifconfig
   ```
2. Verify interface has traffic
3. May be filtered (VPN, virtual)

### Speeds Seem Wrong

1. Compare with Activity Monitor
2. Check for counter rollover
3. Verify collection interval

### IPv6 Not Displaying

1. Check IPv6 is enabled
2. Verify address is assigned:
   ```bash
   ifconfig en0 | grep inet6
   ```

## Related Pages

- [Panel-CPU](Panel-CPU.md) - System monitoring
- [Panel-MEM](Panel-MEM.md) - Memory usage
- [Quick Start](Quick-Start.md) - Basic usage

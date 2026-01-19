# Process Panel

Process management with tree view and detailed analysis.

## Overview

The Process (PROC) panel displays running processes with sorting, filtering, tree view, and per-process resource metrics including GPU usage on Apple Silicon.

```mermaid
graph TB
    subgraph "Process Panel Components"
        List["Process List"]
        Details["Detailed View"]
        Tree["Tree View"]
        Filter["Filter/Search"]
        Actions["Process Actions"]
    end
```

## Displayed Metrics

### Per-Process Information

| Column | Description |
|--------|-------------|
| PID | Process ID |
| Name | Executable name |
| Command | Full command line |
| User | Running user |
| CPU % | CPU utilization |
| GPU % | GPU utilization (Apple Silicon) |
| Memory | Memory usage (bytes or %) |
| Threads | Number of threads |
| State | Process state |
| I/O Read | Disk read operations |
| I/O Write | Disk write operations |

### Process States

| State | Description |
|-------|-------------|
| R | Running |
| S | Sleeping (interruptible) |
| D | Waiting (disk I/O) |
| Z | Zombie |
| T | Stopped |
| t | Tracing |

## Keyboard Shortcuts

### Navigation

| Key | Action |
|-----|--------|
| Up/Down | Navigate list |
| Page Up/Down | Page through list |
| Home/End | Jump to start/end |
| Enter | Open detailed view |
| ESC | Close detailed view |

### Vim Navigation (when enabled)

| Key | Action |
|-----|--------|
| j | Move down |
| k | Move up |
| g | Go to start |
| G | Go to end |

### Sorting

| Key | Action |
|-----|--------|
| Left/Right | Change sort column |
| r | Reverse sort order |
| Click header | Sort by column |

### Filtering

| Key | Action |
|-----|--------|
| f or / | Enter filter mode |
| Delete | Clear filter |
| Enter | Apply filter |
| ESC | Cancel filter |

### View Options

| Key | Action |
|-----|--------|
| e | Toggle tree view |
| c | Toggle per-core CPU |
| % | Toggle memory % vs bytes |
| u | Pause/resume updates |
| F | Follow selected process |

### Tree View Controls

| Key | Action |
|-----|--------|
| + or Space | Expand node |
| - or Space | Collapse node |
| C | Toggle all expanded/collapsed |

### Process Actions

| Key | Action |
|-----|--------|
| K (Shift+k) | Kill process (SIGKILL) |
| s | Send signal to process |
| N | Rename process (display only) |

## Configuration Options

### Display Options

| Option | Values | Description |
|--------|--------|-------------|
| `proc_sorting` | column name | Default sort field |
| `proc_reversed` | true/false | Reverse sort order |
| `proc_tree` | true/false | Enable tree view |
| `proc_per_core` | true/false | CPU % of core vs total |
| `proc_colors` | true/false | CPU colors in list |
| `proc_gradient` | true/false | Darkening gradient |
| `proc_mem_bytes` | true/false | Memory as bytes |
| `proc_show_cmd` | true/false | Show command column |
| `proc_left` | true/false | Process panel on left |
| `proc_aggregate` | true/false | Accumulate child resources |
| `proc_filter_kernel` | true/false | Filter kernel processes |

### GPU Options (Apple Silicon)

| Option | Values | Description |
|--------|--------|-------------|
| `proc_gpu` | true/false | Show GPU column |
| `proc_gpu_graphs` | true/false | Per-process GPU graphs |

### Graph Options

| Option | Values | Description |
|--------|--------|-------------|
| `proc_cpu_graphs` | true/false | Per-process CPU graphs |
| `graph_symbol_proc` | braille/block/tty | Graph style |

## Sorting Fields

Available sort columns:

| Field | Description |
|-------|-------------|
| pid | Process ID |
| name | Process name |
| command | Full command |
| threads | Thread count |
| user | Username |
| memory | Memory usage |
| cpu direct | Immediate CPU % |
| cpu lazy | Averaged CPU % |
| gpu | GPU % (Apple Silicon) |
| io | Total I/O |
| io read | Read I/O |
| io write | Write I/O |
| state | Process state |
| priority | Priority value |
| nice | Nice value |
| runtime | Process runtime |
| cpu time | Total CPU time |
| gpu time | Total GPU time |

## Tree View

### Hierarchy Display

```
├─ launchd (1)
│  ├─ loginwindow (123)
│  │  ├─ Terminal (456)
│  │  │  └─ zsh (789)
│  │  │     └─ mbtop (1234)
│  │  └─ Finder (321)
│  └─ syslogd (234)
└─ kernel_task (0)
```

### Aggregation

When `proc_aggregate` is enabled:
- Parent shows sum of child resources
- CPU % includes all children
- Memory includes all children

## Detailed View

Press Enter on a process to see detailed information:

```
+----------------------------------------+
| Process: mbtop (PID: 1234)             |
| User: username                         |
| State: Running                         |
|----------------------------------------|
| CPU Graph [===========        ] 45%    |
| GPU Graph [====               ] 15%    |
| Memory:   125.5 MB                     |
|----------------------------------------|
| Parent: zsh (789)                      |
| Threads: 8                             |
| Runtime: 00:15:32                      |
| I/O Read: 1.2 GB                       |
| I/O Write: 256 MB                      |
+----------------------------------------+
```

## Process Signals

Available signals when pressing `s`:

| Signal | Number | Description |
|--------|--------|-------------|
| SIGTERM | 15 | Graceful termination |
| SIGKILL | 9 | Force kill |
| SIGSTOP | 17 | Stop process |
| SIGCONT | 19 | Continue stopped |
| SIGHUP | 1 | Hangup |

## GPU Metrics (Apple Silicon)

### Per-Process GPU Usage

Shows which processes are using the GPU:

| Metric | Description |
|--------|-------------|
| GPU % | Current GPU utilization |
| GPU Time | Cumulative GPU time |
| GPU Graph | Usage over time |

### Enabling GPU Columns

1. Open Options menu
2. Enable `proc_gpu`
3. Optionally enable `proc_gpu_graphs`

## Troubleshooting

### High CPU Process Not Visible

1. Check sort order (may be reversed)
2. Verify no filter is active
3. Check if process is kernel-filtered

### GPU Column Empty

1. Requires Apple Silicon
2. Enable `proc_gpu` option
3. Process may not be using GPU

### Tree View Incorrect

1. Process may have reparented
2. Short-lived children may be missed
3. Zombie processes may persist

## Related Pages

- [Panel-CPU](Panel-CPU.md) - CPU monitoring
- [Panel-GPU](Panel-GPU.md) - GPU details
- [Keyboard Shortcuts](Keyboard-Shortcuts.md) - All keys

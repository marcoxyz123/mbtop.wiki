# Contributing to mbtop

This guide covers the programming patterns, code conventions, and quality standards required for contributing to mbtop.

## Table of Contents

- [Development Philosophy](#development-philosophy)
- [Code Architecture](#code-architecture)
- [Programming Patterns](#programming-patterns)
- [Code Style](#code-style)
- [Testing Requirements](#testing-requirements)
- [Submission Process](#submission-process)

## Development Philosophy

mbtop follows three core principles:

1. **Stability First** - A system monitor must never crash, regardless of input
2. **Performance Aware** - Minimal CPU overhead while providing real-time data
3. **Exception-Free** - Use fallback values instead of throwing exceptions

```mermaid
flowchart TD
    subgraph "Design Priorities"
        A[Stability] --> B[Never crash on bad input]
        C[Performance] --> D[Minimize CPU/memory footprint]
        E[Reliability] --> F[Graceful degradation]
    end

    B --> G[Safe Utilities]
    D --> H[Efficient Data Structures]
    F --> I[Fallback Values]
```

## Code Architecture

### Directory Structure

```
mbtop/
├── src/
│   ├── osx/              # macOS-specific implementations
│   │   ├── sensors.mm    # Apple Silicon sensors (Objective-C++)
│   │   └── ...
│   ├── linux/            # Linux implementations
│   ├── freebsd/          # FreeBSD implementations
│   ├── mbtop_tools.hpp   # Safe utilities library
│   ├── mbtop_shared.hpp  # Global state and RAII wrappers
│   ├── mbtop_draw.cpp    # Terminal rendering
│   └── mbtop_menu.cpp    # Options menu system
├── include/
│   └── btop_*.hpp        # Public headers
└── themes/               # Color themes
```

### Namespace Organization

```mermaid
graph TB
    subgraph "Core Namespaces"
        Global["Global - Application state"]
        Runner["Runner - Main loop control"]
        Shared["Shared - Thread-safe metrics"]
        Tools["Tools - Utility functions"]
    end

    subgraph "Subsystem Namespaces"
        Cpu["Cpu - Processor metrics"]
        Mem["Mem - Memory statistics"]
        Net["Net - Network monitoring"]
        Proc["Proc - Process management"]
        Gpu["Gpu - Graphics monitoring"]
        Pwr["Pwr - Power metrics"]
    end

    subgraph "Output Namespaces"
        Logger["Logger - Logging system"]
        Fx["Fx - ANSI formatting"]
        Mv["Mv - Cursor movement"]
        Term["Term - Terminal control"]
    end
```

## Programming Patterns

### Pattern 1: Safe Numeric Conversions

Never use throwing conversions. Always use the safe alternatives from `mbtop_tools.hpp`:

```cpp
// WRONG - throws on invalid input
int value = std::stoi(str);

// CORRECT - returns fallback on failure
int value = stoi_safe(str, 0);
```

Available safe conversions:

| Function | Return Type | Use Case |
|----------|-------------|----------|
| `stoi_safe()` | `int` | Small integers, indices |
| `stol_safe()` | `long` | Large integers |
| `stoll_safe()` | `long long` | Very large values, timestamps |
| `stoull_safe()` | `unsigned long long` | Byte counters, memory sizes |
| `stod_safe()` | `double` | Frequencies, percentages |

### Pattern 2: Safe Arithmetic Operations

Guard against division by zero and underflow:

```cpp
// WRONG - undefined behavior if total is 0
int percent = (used * 100) / total;

// CORRECT - returns 0 if total is 0
int percent = safe_div(used * 100, total, 0);

// WRONG - underflow if previous > current
uint64_t diff = current - previous;

// CORRECT - returns 0 instead of wrapping
uint64_t diff = safe_sub(current, previous);
```

### Pattern 3: Safe Container Access

Use bounds-checked access for vectors and maps:

```cpp
// WRONG - crashes on out-of-bounds
const string& val = vec[idx];

// CORRECT - returns fallback if out of bounds
static const string empty;
const string& val = safe_at(vec, idx, empty);

// For maps with logging
const auto& val = safeVal(map, key, fallback);  // Logs access in debug builds
```

### Pattern 4: RAII Resource Management

All platform resources must use RAII wrappers:

```mermaid
sequenceDiagram
    participant Code as Application Code
    participant RAII as RAII Wrapper
    participant OS as Operating System

    Code->>RAII: Construct wrapper
    RAII->>OS: Acquire resource
    OS-->>RAII: Resource handle

    Note over Code,RAII: Use resource safely

    Code->>RAII: Scope ends (destructor)
    RAII->>OS: Release resource
    OS-->>RAII: Confirmed
```

Example RAII pattern:

```cpp
class IfAddrsPtr {
    ifaddrs* ptr = nullptr;
    int status = -1;
public:
    IfAddrsPtr() { status = getifaddrs(&ptr); }
    ~IfAddrsPtr() { if (ptr) freeifaddrs(ptr); }

    // No copy, no move
    IfAddrsPtr(const IfAddrsPtr&) = delete;
    IfAddrsPtr& operator=(const IfAddrsPtr&) = delete;

    [[nodiscard]] int get_status() const { return status; }
    [[nodiscard]] ifaddrs* get() const { return ptr; }
};
```

### Pattern 5: Thread-Safe Metrics

Use atomics for metrics accessed by multiple threads:

```cpp
// Declaration
inline atomic<long long> cpuTemp{0};
inline atomic<double> cpuPower{0.0};
inline atomic<bool> resized{false};

// Reading (lock-free)
long long temp = cpuTemp.load();

// Writing (lock-free)
cpuTemp.store(new_value);
```

For complex data requiring synchronization:

```cpp
// Declaration
inline mutex history_mutex;
inline deque<double> power_history;

// Safe access
{
    lock_guard<mutex> lock(history_mutex);
    power_history.push_back(value);
    if (power_history.size() > max_size)
        power_history.pop_front();
}
```

### Pattern 6: Scoped Locking

Use the `atomic_lock` class for simple synchronization:

```cpp
inline atomic<bool> active{false};

void process_data() {
    atomic_lock lock(active);  // Sets active = true
    // ... do work ...
}  // Destructor sets active = false
```

### Pattern 7: History Data Structures

Use `deque` for time-series data:

```mermaid
graph LR
    subgraph "Deque Operations"
        A[push_back O1] --> D[deque]
        D --> B[pop_front O1]
        D --> C[random access O1]
    end

    subgraph "Fixed Size Management"
        E[New value] --> F{size > max?}
        F -->|Yes| G[pop_front]
        F -->|No| H[Continue]
        G --> H
    end
```

Implementation pattern:

```cpp
static constexpr size_t max_history = 100;
deque<long long> cpu_history;

void add_sample(long long value) {
    cpu_history.push_back(value);
    while (cpu_history.size() > max_history)
        cpu_history.pop_front();
}
```

### Pattern 8: String View Parameters

Use `string_view` for read-only string parameters:

```cpp
// WRONG - unnecessary copy
void process(const string& str);

// CORRECT - zero-copy
void process(string_view str);
```

### Pattern 9: Error Handling Strategy

```mermaid
flowchart TD
    A[Parse Input] --> B{Valid?}
    B -->|Yes| C[Use Value]
    B -->|No| D[Use Fallback]
    D --> E{Fallback Acceptable?}
    E -->|Yes| C
    E -->|No| F[Log Warning]
    F --> G[Skip/Default]

    C --> H[Continue Processing]
    G --> H
```

## Code Style

### Language Standard

- **C++23** with fallbacks for C++20/17 where needed
- Use modern STL features: ranges, string_view, optional, variant

### Formatting

- **Indentation**: Tabs (displayed as 4 spaces)
- **Braces**: Same line for functions and control structures
- **Line length**: Soft limit 120 characters

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Functions | snake_case | `get_cpu_usage()` |
| Classes | PascalCase | `CpuCollector` |
| Variables | snake_case | `cpu_percent` |
| Constants | UPPER_CASE | `MAX_HISTORY` |
| Namespaces | PascalCase | `Cpu`, `Shared` |
| Template params | PascalCase | `typename T` |

### Operators

Use alternative tokens for logical operators:

```cpp
// Preferred
if (a and b) { }
if (a or b) { }
if (not a) { }

// Avoid
if (a && b) { }
if (a || b) { }
if (!a) { }
```

### Include Order

```cpp
// 1. Corresponding header
#include "mbtop_cpu.hpp"

// 2. Project headers
#include "mbtop_tools.hpp"
#include "mbtop_shared.hpp"

// 3. System headers (alphabetical)
#include <atomic>
#include <string>
#include <vector>

// 4. Platform-specific (guarded)
#ifdef __APPLE__
#include <mach/mach.h>
#endif
```

## Testing Requirements

### Build Verification

Before submitting, verify the build:

```bash
# Clean build
make clean && make

# Debug build (enables additional checks)
make clean && make DEBUG=true

# Run the application
./bin/mbtop
```

### Manual Testing Checklist

- [ ] Application starts without errors
- [ ] All enabled panels render correctly
- [ ] No visual artifacts during resize
- [ ] Memory usage is stable over time
- [ ] CPU overhead remains low (< 2%)
- [ ] Graceful handling of missing sensors

### Code Quality Gates

```mermaid
flowchart LR
    A[Code Change] --> B[Build Check]
    B --> C[Warning Free]
    C --> D[Smoke Test]
    D --> E[Manual Review]
    E --> F[Merge]

    B -->|Fail| X[Fix Required]
    C -->|Warnings| X
    D -->|Crash| X
```

## Submission Process

### Commit Messages

Follow conventional commit format:

```
type(scope): brief description

Longer explanation if needed.

Fixes: #123
```

Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `style`, `test`, `chore`

### Merge Request Requirements

1. **Single Purpose** - One feature or fix per MR
2. **Clean History** - Squash work-in-progress commits
3. **No Regressions** - All existing functionality must work
4. **Documentation** - Update relevant docs if behavior changes

### Code Review Criteria

Reviewers check for:

- Adherence to safe utility patterns
- Proper RAII usage for resources
- Thread safety for shared state
- Performance impact assessment
- Code style compliance

## Quick Reference

### Safe Utility Cheat Sheet

```cpp
// String to number (never throws)
int i = stoi_safe(str, fallback);
long l = stol_safe(str, fallback);
long long ll = stoll_safe(str, fallback);
unsigned long long ull = stoull_safe(str, fallback);
double d = stod_safe(str, fallback);

// Safe arithmetic (never crashes)
T result = safe_div(num, denom, fallback);
T result = safe_mod(num, denom, fallback);
T result = safe_sub(a, b);  // Unsigned underflow safe

// Safe access (never out of bounds)
const T& val = safe_at(vec, idx, fallback);
const T& val = safeVal(map, key, fallback);
```

### Thread Safety Cheat Sheet

```cpp
// Simple flags
atomic<bool> flag{false};

// Metrics
atomic<long long> value{0};

// Complex data
mutex mtx;
{
    lock_guard<mutex> lock(mtx);
    // ... access shared data ...
}

// Scoped lock helper
atomic_lock lock(atomic_flag);
```

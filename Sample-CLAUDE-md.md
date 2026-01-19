# Sample CLAUDE.md for mbtop Development

This is a template CLAUDE.md file for contributors using Claude Code with the mbtop project. Copy this to your project root as `CLAUDE.md`.

---

```markdown
# mbtop Development Guide

## Project Overview

**mbtop** is a macOS system monitor with Apple Silicon support, written in C++23. Fork of btop with extensive enhancements for macOS-specific metrics including GPU, Neural Engine, and power monitoring.

## Repositories

| Remote | URL | Purpose |
|--------|-----|---------|
| gitlab | https://gitlab.berger.sx/mac/mbtop.git | Primary development |
| github | https://github.com/marcoxyz123/mbtop.git | Public releases |

## Critical Rules

### Safety Patterns (MUST FOLLOW)

1. **Never use throwing conversions** - Use safe alternatives:

\`\`\`cpp
// WRONG
int value = std::stoi(str);

// CORRECT
int value = stoi_safe(str, fallback);
\`\`\`

2. **Guard all divisions** - Prevent division by zero:

\`\`\`cpp
// WRONG
int percent = (used * 100) / total;

// CORRECT
int percent = safe_div(used * 100, total, 0);
\`\`\`

3. **Use RAII for resources** - Never manually manage platform handles

4. **Use atomics for shared state** - All cross-thread data must be atomic or mutex-protected

### Code Style

- **Language**: C++23
- **Indentation**: Tabs (4 spaces)
- **Operators**: Use `and`, `or`, `not` instead of `&&`, `||`, `!`
- **Functions**: snake_case
- **Classes**: PascalCase
- **Namespaces**: PascalCase (Cpu, Mem, Net, Proc, Gpu, Pwr)

## Key Files

| File | Purpose |
|------|---------|
| `src/mbtop_tools.hpp` | Safe utility library - reference for patterns |
| `src/mbtop_shared.hpp` | Global state, RAII wrappers, thread-safe metrics |
| `src/osx/sensors.mm` | Apple Silicon sensor access (Objective-C++) |
| `src/mbtop_draw.cpp` | Terminal rendering |
| `src/mbtop_menu.cpp` | Options menu system |

## Build Commands

\`\`\`bash
# Standard build
make

# Debug build
make DEBUG=true

# Clean rebuild
make clean && make

# Run
./bin/mbtop
\`\`\`

## Safe Utilities Reference

\`\`\`cpp
// String conversions (never throw)
stoi_safe(str, fallback)      // int
stol_safe(str, fallback)      // long
stoll_safe(str, fallback)     // long long
stoull_safe(str, fallback)    // unsigned long long
stod_safe(str, fallback)      // double

// Safe arithmetic
safe_div(num, denom, fallback)  // Division
safe_mod(num, denom, fallback)  // Modulo
safe_sub(a, b)                  // Unsigned subtraction

// Safe access
safe_at(vec, idx, fallback)     // Vector bounds check
safeVal(map, key, fallback)     // Map lookup with logging
\`\`\`

## Git Workflow

\`\`\`bash
# Check status before work
git status && git branch

# Work on main branch (small team)
git add -A
git commit -m "type(scope): description"

# Push to primary (GitLab)
git push gitlab main

# Push to public (GitHub) for releases
git push github main
\`\`\`

## Do NOT

- Create packages locally (use GitLab CI/CD)
- Use throwing standard library functions
- Access containers without bounds checking
- Modify shared state without synchronization
- Skip RAII for platform resources
- Use `&&`, `||`, `!` operators (use `and`, `or`, `not`)

## Verification Before Commit

1. `make clean && make` - Builds without errors
2. `make DEBUG=true` - No debug warnings
3. `./bin/mbtop` - Runs without crash
4. Visual inspection - All panels render correctly
```

---

## Customization Notes

When adapting this template for your fork or similar projects:

1. **Update repository URLs** - Replace with your own GitLab/GitHub remotes
2. **Adjust key files** - List the most important files in your codebase
3. **Modify build commands** - Match your build system (make, cmake, etc.)
4. **Add project-specific rules** - Include any unique patterns or constraints

## Why These Rules Matter

### Safe Utilities

System monitors parse data from various sources that may be malformed:
- `/proc` filesystem entries
- `sysctl` output
- IOKit service properties
- Configuration files

Using safe conversions ensures the application continues running even with unexpected input.

### RAII Pattern

Platform resources (IOKit services, network interfaces, file handles) must be properly released. RAII guarantees cleanup even when exceptions occur or early returns are taken.

### Thread Safety

mbtop uses multiple threads:
- Main thread (UI rendering)
- Collector threads (CPU, GPU, sensors)
- Input thread

Atomics and mutexes prevent data races and ensure consistent metrics display.

### Alternative Operators

The `and`, `or`, `not` keywords improve readability and reduce bugs from typos (`&` vs `&&`). They are standard C++ and supported by all modern compilers.

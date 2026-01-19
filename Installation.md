# Installation

Build and installation instructions for mbtop.

## Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| macOS | 12.0 (Monterey) | 14.0+ (Sonoma) |
| Hardware | Apple Silicon M1 | M2/M3/M4 |
| Xcode CLT | 14.0+ | Latest |
| Terminal | 80x24 | 200x60+ |

## Quick Install

### From Release Package

Download the latest `.pkg` installer from [GitHub Releases](https://github.com/marcoxyz123/mbtop/releases):

```bash
# Install the package
sudo installer -pkg mbtop-*-macos-arm64.pkg -target /

# Verify installation
mbtop --version
```

### From Tarball

```bash
# Download and extract
curl -LO https://github.com/marcoxyz123/mbtop/releases/latest/download/mbtop-*-macos-arm64.tar.gz
tar -xzf mbtop-*-macos-arm64.tar.gz

# Move to PATH
sudo mv mbtop /usr/local/bin/

# Verify
mbtop --version
```

## Building from Source

### Prerequisites

Install Xcode Command Line Tools:

```bash
xcode-select --install
```

### Build Steps

```mermaid
flowchart LR
    A[Clone Repository] --> B[Run make]
    B --> C[Binary in bin/]
    C --> D[Optional: make install]
```

```bash
# Clone the repository
git clone https://github.com/marcoxyz123/mbtop.git
cd mbtop

# Build
make

# Run directly
./bin/mbtop

# Or install system-wide
sudo make install
```

### Build Options

| Command | Description |
|---------|-------------|
| `make` | Standard release build |
| `make DEBUG=true` | Debug build with symbols |
| `make clean` | Remove object files |
| `make distclean` | Remove all build artifacts |
| `sudo make install` | Install to system |
| `sudo make uninstall` | Remove installation |

### Build Flags

The build system automatically detects Apple Silicon and enables GPU support:

```bash
# Check if GPU support is enabled
make | grep GPU_SUPPORT
```

For manual control:

```bash
# Force GPU support
make GPU_SUPPORT=true

# Disable GPU support
make GPU_SUPPORT=false
```

## Installation Paths

When using `make install`, files are placed in:

| Component | Path |
|-----------|------|
| Binary | `/usr/local/bin/mbtop` |
| Themes | `/usr/local/share/mbtop/themes/` |
| Man page | `/usr/local/share/man/man1/mbtop.1` |
| Desktop entry | `/usr/local/share/applications/mbtop.desktop` |

### Custom Install Prefix

```bash
# Install to custom location
sudo make install PREFIX=/opt/mbtop

# Add to PATH
export PATH="/opt/mbtop/bin:$PATH"
```

## Configuration

mbtop stores configuration in:

```
~/.config/mbtop/mbtop.conf
```

The directory is created automatically on first run.

### Custom Themes

User themes can be placed in:

```
~/.config/mbtop/themes/
```

## Verifying Installation

```bash
# Check version
mbtop --version

# Check help
mbtop --help

# Run with debug output
mbtop --debug
```

## Troubleshooting

### Build Fails with Missing Headers

Ensure Xcode CLT is installed:

```bash
xcode-select --install
```

### GPU Metrics Not Available

1. Verify Apple Silicon Mac:
   ```bash
   sysctl -n machdep.cpu.brand_string
   # Should show "Apple M1/M2/M3/M4..."
   ```

2. Check GPU support was compiled:
   ```bash
   mbtop --version
   # Should mention GPU support
   ```

### Permission Issues

Some metrics require elevated permissions. If values show as 0:

```bash
# Run with sudo (not recommended for regular use)
sudo mbtop
```

## Uninstallation

### If Installed via make

```bash
sudo make uninstall
```

### If Installed via Package

```bash
# Remove binary
sudo rm /usr/local/bin/mbtop

# Remove support files
sudo rm -rf /usr/local/share/mbtop
sudo rm /usr/local/share/man/man1/mbtop.1
```

### Remove Configuration

```bash
rm -rf ~/.config/mbtop
```

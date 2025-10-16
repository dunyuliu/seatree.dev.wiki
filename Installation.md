
# Installation Guide

## System Requirements

- **Linux**: Ubuntu 22.04 or later (recommended)
- **macOS**: macOS 10.15 or later
- **Dependencies**: Python 3.8+, GTK4, GMT 4.5.18, NetCDF 4.9.3

## Quick Start (Ubuntu 22.04)

### Method 1: Full Installation with Package Manager

```bash
# Clone SEATREE from GitHub repository
git clone https://github.com/dunyuliu/seatree.dev
cd seatree.dev

# Install Ubuntu packages, netcdf, gmt, and seatree
./install.seatree.sh -e ubuntu
```

### Method 2: Manual Dependencies Installation

If you already have Ubuntu packages installed:

```bash
# Clone repository
git clone https://github.com/thwbecker/seatree.git
cd seatree

# Install netcdf, gmt4, and seatree only
./install.seatree.sh -m ubuntu
```

## Running SEATREE

After installation, start SEATREE with:

```bash
python3 run.seatree.py
```

Or directly run the GUI:

```bash
./python3/seatree/gui/SEATREE.py
```

## Platform-Specific Instructions

### Linux Installation

For Ubuntu/Debian-based systems:

```bash
# Install system dependencies
sudo apt-get update
sudo apt-get install -y \
    python3-gi python3-gi-cairo gir1.2-gtk-4.0 \
    python3-matplotlib python3-numpy \
    build-essential gfortran \
    libnetcdf-dev netcdf-bin

# Clone and install SEATREE
git clone https://github.com/thwbecker/seatree.git
cd seatree
./install.seatree.sh -m ubuntu
```

### macOS Installation

**Note**: SEATREE on macOS currently has known issues with GTK4 (see [Troubleshooting](Troubleshooting)).

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install dependencies
brew install python@3 gtk4 pygobject3 netcdf gmt@4

# Clone and install SEATREE
git clone https://github.com/thwbecker/seatree.git
cd seatree
./install.seatree.sh -m macos
```

The installer will automatically:
- Build binaries in architecture-specific directories
- Look for executables in `$ARCH` subdirectories
- Fall back to parent directory if ARCH-specific path doesn't exist

## Installation Verification

After installation, verify it worked:

```bash
# Check configuration
cat ~/.seatree/conf.xml

# Check installed modules
ls -la modules/

# Test run
python3 run.seatree.py
```

Look for the module selection dialog. If it appears, installation was successful!

## Alternative Installation Methods

### VirtualBox Installation

For VirtualBox images and other download options, see:
http://www-udc.ig.utexas.edu/external/becker/seatree/wiki/download.html


## Troubleshooting Installation

If you encounter errors:

1. **Check log file**: `cat tmp/log`
2. **Verify dependencies**: Ensure all system packages are installed
3. **Check permissions**: Make sure installation scripts are executable
4. **GMT version**: SEATREE requires GMT 4.5.18 (not GMT 5 or 6)
5. **Python version**: Python 3.8 or later required

See [Troubleshooting](Troubleshooting) for platform-specific issues.